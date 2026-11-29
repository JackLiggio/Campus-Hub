# UML Sequence Diagrams for Priority Use Cases — Campus Hub — Team 5

**Final Project Documentation — Item 7**
**Owner:** Josias Daniels
**Sprint:** 09 (Final Sprint)

One sequence diagram per priority use case, as assigned in the Sprint 09 plan.
The diagrams use the **SD numbers the source code itself uses** — every
controller and command in `planner/` names the sequence diagram it belongs to
(for example `add_item.py` is marked "US-05, UC-03, SD-03") — so this document
and the code cannot drift apart.

The participants are the same in almost every diagram, because the app is built
that way on purpose:

| Participant | What it is |
| --- | --- |
| Student | The person using Campus Hub (the actor) |
| Browser / Page | The HTML page the student sees (`planner/templates/planner/`) |
| urls.py | The router: matches the web address to a controller function |
| Controller | One small function per page; it only passes the request on |
| CommandInvoker | Runs a command and remembers it so the action can be undone |
| Command | One class per user action (the **Command** pattern) |
| Creator (Factory) | One class per item type; builds items (the **Factory Method** pattern) |
| Item / Course / Student | The model classes — the data itself |
| Database | SQLite, reached through Django's model layer |
| Services | Helpers: `ItemFilter`, `WeekCalendar`, `EmailService` |

Two rules show up in every diagram:

1. **The controller never does the work itself.** It builds a command and hands
   it to the `CommandInvoker`, which calls `execute()`.
2. **Every action that changes data can be undone.** The command stores a
   `memo` of what it did, and the success message on the next page carries an
   **Undo** button.

Diagrams are written in PlantUML, the same format as the Item 6 class diagram,
so they render in GitHub viewers and PlantUML tools.

---

## SD-01 — Sign up (create an account) — US-01 / UC-01

```plantuml
@startuml
actor Student
participant "Browser\n(signup.html)" as Page
participant "urls.py" as Router
participant "account_controller\nsign_up()" as Controller
participant "Student / User\n(model)" as Model
database Database

Student -> Page : open /signup/, fill name, email, password x2, submit
Page -> Router : POST /signup/
Router -> Controller : sign_up(request)
Controller -> Controller : check passwords match,\nemail not already used
alt details are valid
  Controller -> Model : create account
  Model -> Database : INSERT student row
  Database --> Model : saved
  Controller -> Controller : log the new student in (session)
  Controller --> Page : redirect to My Planner\n+ "Welcome" message
else something is wrong
  Controller --> Page : show the form again\nwith the error list
end
@enduml
```

**In words:** the account controller checks the form itself (accounts do not go
through a command — there is nothing to undo about creating your own account),
creates the student, starts a session, and lands the new user on My Planner.

---

## SD-02 — Log in and log out — US-02 / UC-02

```plantuml
@startuml
actor Student
participant "Browser\n(login.html)" as Page
participant "urls.py" as Router
participant "account_controller\nlog_in() / log_out()" as Controller
participant "Django auth\n(session)" as Auth

Student -> Page : enter email + password, submit
Page -> Router : POST /login/
Router -> Controller : log_in(request)
Controller -> Auth : authenticate(email, password)
alt credentials are right
  Auth --> Controller : the student
  Controller -> Auth : start session
  Controller --> Page : redirect to My Planner
else credentials are wrong
  Controller --> Page : login page again\n+ "Please fix the following" errors
end

Student -> Page : click "Log out"
Page -> Router : POST /logout/
Router -> Controller : log_out(request)
Controller -> Auth : end session
Controller --> Page : Welcome page
@enduml
```

**In words:** logging out is a POST, not a link, because it changes something
(it ends the session). Every planner page is behind `@login_required`: a
visitor who asks for a planner address is sent to this login page first.

---

## SD-03 — Add a single item — US-05 / UC-03

This is the diagram where the two design patterns meet, and the one the code
comments point to most often.

```plantuml
@startuml
actor Student
participant "Browser\n(item_form.html)" as Page
participant "urls.py" as Router
participant "item_controller\nadd_item()" as Controller
participant "CommandInvoker" as Invoker
participant "AddItemCommand" as Command
participant "Creator\n(factory registry)" as Factory
participant "Item (model)" as Item
database Database

Student -> Page : fill the form (title, type, class,\ndate, time, location, notes), submit
Page -> Router : POST /items/add/
Router -> Controller : add_item(request)
Controller -> Invoker : run(AddItemCommand)
Invoker -> Command : execute()
Command -> Factory : get_creator(item_type)
Factory --> Command : the creator for that type\n(e.g. AssignmentCreator)
Command -> Factory : create_item(student, form data)
Factory --> Command : a new Item (not saved yet)
Command -> Item : validate() + creator.extra_errors(item)
alt no errors
  Command -> Item : save()
  Item -> Database : INSERT item row
  Command -> Command : memo = { item_id }  (for Undo)
  Command --> Invoker : True + 'Added "..."'
  Invoker --> Controller : success
  Controller --> Page : redirect to My Planner\n+ success message with Undo
else errors
  Command --> Invoker : False + error list
  Invoker --> Controller : errors
  Controller --> Page : the form again, values kept,\nerrors at the top
end
@enduml
```

**In words:** there is no `if/else` on the item type anywhere in the command.
The factory registry hands back the right creator for the type the student
picked, the creator builds the item, the item is checked against the rules for
all items *plus* the rules for its type, and only then is it saved.

---

## SD-04 — Add a repeating event — US-06 / UC-04

```plantuml
@startuml
actor Student
participant "Browser\n(event_form.html)" as Page
participant "urls.py" as Router
participant "event_controller\nadd_event()" as Controller
participant "CommandInvoker" as Invoker
participant "AddRepeatingEventCommand" as Command
participant "RepeatingEvent\n(model)" as Event
database Database

Student -> Page : fill the form (title, type, repeat days,\nstart/end time, first date, last date), submit
Page -> Router : POST /events/add/
Router -> Controller : add_event(request)
Controller -> Invoker : run(AddRepeatingEventCommand)
Invoker -> Command : execute()
Command -> Event : build the series (pattern + dates)
Command -> Event : validate()
alt no errors
  Command -> Event : save()
  Event -> Database : INSERT repeating event row
  Command -> Command : memo = { event_id }  (for Undo)
  Command --> Invoker : True + success message
  Invoker --> Controller : success
  Controller --> Page : redirect to the Calendar
else errors
  Controller --> Page : the form again + error list
end
@enduml
```

**In words:** one form creates the whole series (for example "Wrestling
practice, Mon–Thu, 12:15–1:15, Sep 1 – Dec 15"). The calendar and the planner
expand the series into single days when they display it. Editing or deleting
one occurrence goes through the matching edit/delete event commands.

---

## SD-05 — Edit an item — US-07 / UC-05

```plantuml
@startuml
actor Student
participant "Browser\n(item_detail / item_form)" as Page
participant "urls.py" as Router
participant "item_controller\nedit_item()" as Controller
participant "CommandInvoker" as Invoker
participant "EditItemCommand" as Command
participant "Item (model)" as Item
database Database

Student -> Page : open the item, click Edit
Page -> Router : GET /items/<id>/edit/
Router -> Controller : edit_item(request, item_id)
Controller -> Item : load the item (404 if not theirs)
Controller --> Page : the form, filled with current values
Student -> Page : change fields, submit
Page -> Router : POST /items/<id>/edit/
Router -> Controller : edit_item(request, item_id)
Controller -> Invoker : run(EditItemCommand)
Invoker -> Command : execute()
Command -> Command : memo = old field values  (for Undo)
Command -> Item : apply changes + validate()
alt no errors
  Command -> Item : save()
  Item -> Database : UPDATE item row
  Command --> Invoker : True + success message
  Controller --> Page : redirect to the item detail page
else errors
  Controller --> Page : the form again + error list
end
@enduml
```

**In words:** the undo memo for an edit is the *old* values, so Undo puts the
item back exactly as it was.

---

## SD-06 — Delete an item — US-04 / UC-06

```plantuml
@startuml
actor Student
participant "Browser\n(item_confirm_delete.html)" as Page
participant "urls.py" as Router
participant "item_controller\ndelete_item()" as Controller
participant "CommandInvoker" as Invoker
participant "DeleteItemCommand" as Command
participant "Item (model)" as Item
database Database

Student -> Page : open the item, click Delete
Page -> Router : GET /items/<id>/delete/
Router -> Controller : delete_item(request, item_id)
Controller --> Page : "Are you sure?" page
Student -> Page : confirm
Page -> Router : POST /items/<id>/delete/
Router -> Controller : delete_item(request, item_id)
Controller -> Invoker : run(DeleteItemCommand)
Invoker -> Command : execute()
Command -> Command : memo = the item's full data  (for Undo)
Command -> Item : delete()
Item -> Database : DELETE item row
Command --> Invoker : True + success message
Controller --> Page : redirect to My Planner\n+ success message with Undo
@enduml
```

**In words:** deleting always asks first (GET shows the confirmation page,
POST does the delete). Undo re-creates the item from the memo.

---

## SD-07 — Mark an item complete — US-08 / UC-07

```plantuml
@startuml
actor Student
participant "Browser\n(item_list.html)" as Page
participant "urls.py" as Router
participant "item_controller\nmark_complete()" as Controller
participant "CommandInvoker" as Invoker
participant "MarkCompleteCommand" as Command
participant "Item (model)" as Item
database Database

Student -> Page : click the round tick button on an item
Page -> Router : POST /items/<id>/complete/  (done=1)
Router -> Controller : mark_complete(request, item_id)
Controller -> Invoker : run(MarkCompleteCommand)
Invoker -> Command : execute()
Command -> Item : completed = True, save()
Item -> Database : UPDATE item row
Command --> Invoker : True
Controller --> Page : My Planner again — the item\nnow shows under "Completed"
@enduml
```

**In words:** the same command with `done=0` un-completes an item, which is
also how Undo works here.

---

## SD-08 — Delete several completed items at once — UC-08

```plantuml
@startuml
actor Student
participant "Browser\n(item_list.html)" as Page
participant "urls.py" as Router
participant "item_controller\ndelete_selected()" as Controller
participant "CommandInvoker" as Invoker
participant "DeleteSelectedCommand" as Command
participant "Item (model)" as Item
database Database

Student -> Page : tick the checkboxes on completed\nitems, click "Delete selected"
Page -> Router : POST /items/delete-selected/
Router -> Controller : delete_selected(request)
Controller -> Invoker : run(DeleteSelectedCommand)
Invoker -> Command : execute()
Command -> Command : memo = data of every item  (for Undo)
loop for each selected item
  Command -> Item : delete()
  Item -> Database : DELETE item row
end
Command --> Invoker : True + success message
Controller --> Page : My Planner + success message with Undo
@enduml
```

---

## SD-09 — Add a class or activity — UC-09

```plantuml
@startuml
actor Student
participant "Browser\n(course_form.html)" as Page
participant "urls.py" as Router
participant "course_controller\nadd_course()" as Controller
participant "CommandInvoker" as Invoker
participant "AddCourseCommand" as Command
participant "Course (model)" as Course
database Database

Student -> Page : fill the form (name, code optional,\ncolour, activity checkbox), submit
Page -> Router : POST /courses/add/
Router -> Controller : add_course(request)
Controller -> Invoker : run(AddCourseCommand)
Invoker -> Command : execute()
Command -> Course : build + validate()
alt no errors
  Command -> Course : save()
  Course -> Database : INSERT course row
  Command --> Invoker : True + success message
  Controller --> Page : redirect to Classes page
else errors
  Controller --> Page : the form again + error list
end
@enduml
```

---

## SD-10 — Drop a class or activity — UC-10

```plantuml
@startuml
actor Student
participant "Browser\n(course_confirm_drop.html)" as Page
participant "urls.py" as Router
participant "course_controller\ndrop_course()" as Controller
participant "CommandInvoker" as Invoker
participant "DropCourseCommand" as Command
participant "Course (model)" as Course
database Database

Student -> Page : on Classes, click Drop next to a class
Page -> Router : GET /courses/<id>/drop/
Router -> Controller : drop_course(request, course_id)
Controller --> Page : "Are you sure?" page
Student -> Page : confirm
Page -> Router : POST /courses/<id>/drop/
Router -> Controller : drop_course(request, course_id)
Controller -> Invoker : run(DropCourseCommand)
Invoker -> Command : execute()
Command -> Course : delete()
Course -> Database : DELETE course row
Command --> Invoker : True + success message
Controller --> Page : redirect to Classes page
@enduml
```

---

## SD-13 — View the weekly calendar (and open an item) — US-12 / UC-13

```plantuml
@startuml
actor Student
participant "Browser\n(calendar_week.html)" as Page
participant "urls.py" as Router
participant "calendar_controller\nshow_week()" as Controller
participant "WeekCalendar\n(service)" as Service
participant "Item / RepeatingEvent\n(models)" as Models
database Database

Student -> Page : open Calendar (or Previous / Next week)
Page -> Router : GET /calendar/?week=2026-11-23
Router -> Controller : show_week(request)
Controller -> Service : build the week starting that date
Service -> Models : items due that week +\nevents that fall in that week
Models -> Database : SELECT for the 7 days
Database --> Models : rows
Models --> Service : items and events
Service --> Controller : 7 day columns, each with its items
Controller --> Page : the week grid
Student -> Page : click an item
Page -> Router : GET /items/<id>/
Router -> Controller : item detail (item_controller)
Controller --> Page : item_detail.html — every field,\nnotes, Edit / Delete buttons
@enduml
```

**In words:** the calendar is a *view*, not a command — nothing changes, so
there is no command and no Undo. The `WeekCalendar` service does the date
maths (which 7 days, what falls on each) so the controller stays small.
Filtering the planner list works the same way, through the `ItemFilter`
service (UC-11 / UC-12).

---

## SD-14 — Send the daily reminder email — US-10 / UC-14

```plantuml
@startuml
actor "Scheduler\n(manage.py send_reminders)" as Clock
participant "DailyReminderJob\n(service)" as Job
participant "Student (model)" as Student
participant "Item (model)" as Item
database Database
participant "EmailService" as Email

Clock -> Job : run once each morning
Job -> Student : students with the reminder turned ON
Student -> Database : SELECT
loop for each of those students
  Job -> Item : what is due today + coming this week
  Item -> Database : SELECT
  Database --> Item : rows
  Job -> Email : build that student's email
  Email --> Student : one email listing today's\nand this week's items
end
@enduml
```

**In words:** in the demo setup the "email" is printed in the terminal (the
console email backend), but the flow is identical with a real mail server:
the job only emails students who left the setting on (see SD-15).

---

## SD-15 — Turn the daily reminder email on or off — US-11

```plantuml
@startuml
actor Student
participant "Browser\n(settings.html)" as Page
participant "urls.py" as Router
participant "settings_controller\nsettings()" as Controller
participant "Student (model)" as Student
database Database

Student -> Page : tick or untick "Daily reminder email", click Save
Page -> Router : POST /settings/
Router -> Controller : settings(request)
Controller -> Student : save the new preference
Student -> Database : UPDATE student row
Controller --> Page : Settings page + "Saved" message
@enduml
```

**In words:** a settings change is a preference, not a planner action, so —
like sign up — it does not go through a command and has no Undo.

---

## SD-16 — Administrator deletes a student account — admin story / UC-16

```plantuml
@startuml
actor Administrator
participant "Browser\n(admin_students.html)" as Page
participant "urls.py" as Router
participant "admin_controller" as Controller
participant "Student (model)" as Student
database Database

Administrator -> Page : open Admin, search for the student
Page -> Router : GET /admin/students/?q=...
Router -> Controller : list_students(request)
Controller -> Student : matching students\n(name, email, item count, joined date)
Controller --> Page : the students table
Administrator -> Page : click Delete next to a student
Controller --> Page : "Are you sure?" page
Administrator -> Page : confirm
Page -> Router : POST (delete)
Router -> Controller : delete_student(request)
Controller -> Student : delete the account\n(and all of its items with it)
Student -> Database : DELETE student + item rows
Controller --> Page : students table + success message
@enduml
```

**In words:** the Admin menu only appears for staff accounts, and the
controller checks for staff again on every admin address — hiding the menu is
not the security, the check is.

---

## How these diagrams connect to the rest of the documentation

- **Item 2 (Use Cases / User Stories):** every diagram above names the US/UC
  it implements; the numbering matches the code comments one-for-one.
- **Item 4 (Detailed Design):** the controller → invoker → command → factory
  flow drawn here is the module structure described in the Build Plan
  (`docs/09 - Source Code/BUILD_PLAN.md`).
- **Item 6 (UML Class Diagrams):** the participants in these diagrams are the
  classes in the class diagram — controllers, commands, creators, models,
  services.
- **Item 8 (Wireframes):** the pages named in each diagram (`item_list.html`,
  `item_form.html`, …) are the screens drawn in the wireframes document.

*Drawn from the production code in `planner/` — controllers, commands,
factories, models and services — and the routes in `planner/urls.py`.*
