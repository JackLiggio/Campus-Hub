# Wireframes for the UI Design — Campus Hub — Team 5

**Final Project Documentation — Item 8**
**Owner:** Josias Daniels
**Sprint:** 09 (Final Sprint)

This document shows the wireframe (layout sketch) of every screen in Campus Hub.
Each wireframe was drawn from the real page it describes — the matching Django
template in `planner/templates/planner/` — so the fields, buttons and labels below
are the ones the finished app actually shows, in the same order.

Wireframes are deliberately plain: boxes show *where things go*, not colours or
final styling. The app's real styling comes from Bootstrap plus our own
`campus_hub.css` on top of it (see Item 5 — Tech Stack and Tools).

---

## 0. The shared frame (every page)

Every page in Campus Hub uses the same frame (`base.html`). Only the middle
"content" block changes from page to page.

```
+----------------------------------------------------------------------------+
| Campus Hub                                    [Log in]  [Sign up]          |  <- visitor
+----------------------------------------------------------------------------+
|                                                                            |
|                          ... page content ...                              |
|                                                                            |
+----------------------------------------------------------------------------+

+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings | Admin* |         |  <- logged in
|                                          Sally v   [Log out]               |
+----------------------------------------------------------------------------+
| [ green success message ............................... ]  [ Undo ]        |
| [ red error list: "Please fix the following: ..."       ]                  |
|                                                                            |
|                          ... page content ...                              |
|                                                                            |
+----------------------------------------------------------------------------+
```

- `Admin*` only appears for staff accounts.
- Success messages appear at the top after every action. Actions that can be
  undone (add, edit, delete, complete) include an **Undo** button in the message.
- On a phone the menu collapses into a **hamburger button** (see Section 14).

---

## 1. Welcome / Landing page  —  `welcome.html`  (US-66)

What a visitor who is not logged in sees first.

```
+----------------------------------------------------------------------------+
| Campus Hub                                    [Log in]  [Sign up]          |
+----------------------------------------------------------------------------+
|                                                                            |
|                            Campus Hub                                      |
|      Assignments, tests, meetings, job shifts and clubs.                   |
|                Everything in one place.                                    |
|                                                                            |
|              [ Create a free account ]   [ Log in ]                        |
|                                                                            |
|  +------------------+  +------------------+  +------------------+          |
|  | One list         |  | Your week        |  | Daily reminder   |          |
|  | See everything   |  | Spot the busy    |  | A morning email  |          |
|  | that is due,     |  | days early on    |  | lists what is    |          |
|  | soonest first,   |  | the weekly       |  | coming up this   |          |
|  | and tick things  |  | calendar.        |  | week.            |          |
|  | off.             |  |                  |  |                  |          |
|  +------------------+  +------------------+  +------------------+          |
+----------------------------------------------------------------------------+
```

- If the visitor is already logged in, the two buttons are replaced by
  "You are logged in as …" and the nav frame for logged-in users is used.

---

## 2. Sign up  —  `signup.html`  (US-01 / UC-01)

```
+----------------------------------------------------------------------------+
| Campus Hub                                    [Log in]  [Sign up]          |
+----------------------------------------------------------------------------+
|                                                                            |
|   Create your account                                                      |
|                                                                            |
|   Your name    [____________________________________]                      |
|   Email        [____________________________________]                      |
|   Password     [____________________________________]                      |
|   Password     [____________________________________]                      |
|   again                                                                    |
|                                                                            |
|                [ Sign up ]                                                 |
+----------------------------------------------------------------------------+
```

---

## 3. Log in  —  `login.html`  (US-02 / UC-02)

```
+----------------------------------------------------------------------------+
| Campus Hub                                    [Log in]  [Sign up]          |
+----------------------------------------------------------------------------+
|                                                                            |
|   Log in                                                                   |
|                                                                            |
|   Email        [____________________________________]                      |
|   Password     [____________________________________]                      |
|                                                                            |
|                [ Log in ]                                                  |
+----------------------------------------------------------------------------+
```

---

## 4. My Planner (home page after login)  —  `item_list.html`

The main screen of the app (US-03, US-05, US-08, US-09; UC-03, UC-07,
UC-11, UC-12). Everything due, soonest first.

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
| My Planner                                                                 |
|                                                                            |
| [ Due soon:  CS-312 Homework 7,  Wrestling practice weigh-in ]             |
|                                                                            |
| Class or activity [ All            v ]   Type [ All        v ]  [ Filter ] |
|                                                                            |
| [ + Add item ]   [ + Add repeating event ]                                 |
|                                                                            |
| To do (3)                                                                  |
| +------------------------------------------------------------------------+ |
| | ( )  CS-312 Homework 7        [Assignment] [CS-312]  [Due Fri 11:59p]  | |
| | ( )  Team lift                [Activity]   [Wrestling] [Today 8:00a]   | |
| | ( )  Buy team snacks          [Task]       [Personal]  [Sat]           | |
| +------------------------------------------------------------------------+ |
|   ( ) = round tick button: click to mark the item complete                 |
|                                                                            |
| Completed (1)                                                              |
| +------------------------------------------------------------------------+ |
| | (x)  Read chapter 4           [Assignment] [CS-312]                    | |
| +------------------------------------------------------------------------+ |
| [ Delete selected completed ]                                              |
+----------------------------------------------------------------------------+
```

- The **Due soon** banner only appears when something is due today or tomorrow.
- The two filters (class/activity, item type) narrow the list; "Show all"
  appears while a filter is active.
- Clicking an item's title opens its detail page (Section 5).
- Empty state (US-69): when there is nothing to do, the list area shows
  "You're all caught up!" instead of a blank page.

---

## 5. Item detail  —  `item_detail.html`  (US-67)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
| < Back to My Planner                                                       |
|                                                                            |
|   CS-312 Homework 7                                   [ Assignment badge ] |
|                                                                            |
|   Class:        CS-312                                                     |
|   Due:          Friday, Nov 29, 11:59 PM                                   |
|   Priority:     High                                                       |
|   Status:       Not completed / Completed                                  |
|   Subtasks:     (listed here when the item has them)                       |
|   Attachment:   (link shown when the item has one)                         |
|   Repeats:      (rule shown when the item repeats)                         |
|                                                                            |
|   Notes                                                                    |
|   ----------------------------------------------------------               |
|   (the notes typed when the item was created)                              |
|                                                                            |
|   [ Edit ]   [ Delete ]        [ See this week on the Calendar ]           |
+----------------------------------------------------------------------------+
```

---

## 6. Add / Edit item form  —  `item_form.html`  (US-05, US-07 / UC-03, UC-05)

The same form is used for adding and editing; only the heading changes
("Add item" / "Edit item").

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
|   Add item                                                                 |
|                                                                            |
|   Title              [______________________________________________]      |
|   Type               [ Assignment                               v ]      |
|   Class or activity  [ CS-312                                   v ]      |
|   Date               [ 2026-11-29 ]                                        |
|   Time (due or start)[ 23:59      ]                                        |
|   End time (optional)[            ]                                        |
|   Location           [______________________________________________]      |
|   Notes              [______________________________________________]      |
|                      [______________________________________________]      |
|                                                                            |
|   [ Save ]   [ Cancel ]                                                    |
+----------------------------------------------------------------------------+
```

---

## 7. Add repeating event form  —  `event_form.html`  (US-06 / UC-04)

For things that happen every week, like practice or a work shift. One form
creates the whole series.

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
|   Add repeating event                                                      |
|                                                                            |
|   Title              [ Wrestling practice                           ]      |
|   Type               [ Activity                                 v ]      |
|   Repeats            [ Weekly                                   v ]      |
|                      [x] Mon  [x] Tue  [x] Wed  [x] Thu  [ ] Fri ...       |
|   Start time         [ 12:15 ]                                             |
|   End time           [ 13:15 ]                                             |
|   First date         [ 2026-09-01 ]                                        |
|   Last date          [ 2026-12-15 ]                                        |
|   Location           [______________________________________________]      |
|   Class or activity  [ Wrestling                                v ]      |
|                                                                            |
|   [ Save ]   [ Cancel ]                                                    |
+----------------------------------------------------------------------------+
```

---

## 8. Weekly calendar  —  `calendar_week.html`  (US-12 / UC-13)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
| < Previous week      Nov 23 to Nov 29, 2026           Next week >          |
|                                          [ + Add repeating event ]         |
| +---------+---------+---------+---------+---------+---------+---------+    |
| | Mon 23  | Tue 24  | Wed 25  | Thu 26  | Fri 27  | Sat 28  | Sun 29  |    |
| +---------+---------+---------+---------+---------+---------+---------+    |
| | Lift    |         | Practice| Practice| Practice| Practice| HW 7    |    |
| | 8:00a   |         | 12:15p  | 12:15p  | 7:00a   | 9:30a   | 11:59p  |    |
| |         | Class   |         |         |         |         |         |    |
| |         | 9:30a   |         |         |         |         |         |    |
| +---------+---------+---------+---------+---------+---------+---------+    |
|   Clicking an item opens its detail page; clicking an event opens the      |
|   event for that day.                                                      |
+----------------------------------------------------------------------------+
```

---

## 9. Classes and activities  —  `course_list.html`  (UC-09, UC-10)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
| Classes and activities                        [ + Add a class or activity ]|
|                                                                            |
| +------------------------------------------------------------------------+ |
| | [blue]  CS-312  Software Engineering                        [ Drop ]   | |
| | [red]   Wrestling (activity)                                [ Drop ]   | |
| | [green] Work study — Rock Wall                              [ Drop ]   | |
| +------------------------------------------------------------------------+ |
|   Each row shows the colour chosen for that class/activity; the same       |
|   colour is used for its items on the planner and the calendar.            |
+----------------------------------------------------------------------------+
```

- "Drop" asks for confirmation first (Section 13).

---

## 10. Add a class or activity form  —  `course_form.html`  (UC-09)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
|   Add a class or activity                                                  |
|                                                                            |
|   Name             [______________________________________________]        |
|   Code (optional)  [__________________]                                    |
|   Color            [ pick a colour ]                                       |
|   [ ] This is an activity (club, job...), not a class                      |
|                                                                            |
|   [ Save ]   [ Cancel ]                                                    |
+----------------------------------------------------------------------------+
```

---

## 11. Settings  —  `settings.html`  (US-10, US-11 / UC-14)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings |  Sally [Log out] |
+----------------------------------------------------------------------------+
|   Settings                                                                 |
|                                                                            |
|   [x] Daily reminder email                                                 |
|       One email each morning listing what is due today                     |
|       and coming up this week.                                             |
|                                                                            |
|   [ Save ]                                                                 |
+----------------------------------------------------------------------------+
```

---

## 12. Admin — student list  —  `admin_students.html`  (staff only)

```
+----------------------------------------------------------------------------+
| Campus Hub | My Planner | Calendar | Classes | Settings | Admin | Jodi     |
+----------------------------------------------------------------------------+
|   Students                                                                 |
|   Search [______________________________]  [ Search ]                      |
|                                                                            |
|   Name              Email                 Items   Joined                   |
|   ----------------  --------------------  -----   ----------               |
|   Sally Student     sally@example.edu     14      Sep 2026   [ Delete ]    |
|   Josias Daniels    josias@...            9       Sep 2026   [ Delete ]    |
|   ...                                                                      |
+----------------------------------------------------------------------------+
```

- Deleting a student asks for confirmation first (Section 13) and removes
  the account and all of its items.

---

## 13. Confirmation pages  —  `item_confirm_delete.html`, `course_confirm_drop.html`, `admin_confirm_delete.html`

Every destructive action uses the same simple pattern:

```
+----------------------------------------------------------------------------+
|                                                                            |
|   Are you sure you want to delete "CS-312 Homework 7"?                     |
|                                                                            |
|   This cannot be undone from this page (a one-time Undo is offered         |
|   in the success message after planner item actions).                      |
|                                                                            |
|   [ Yes, delete ]   [ Cancel ]                                             |
|                                                                            |
+----------------------------------------------------------------------------+
```

---

## 14. The same screens on a phone (responsive behaviour)

Campus Hub is built on Bootstrap, so the same pages rearrange themselves on a
narrow screen instead of shrinking:

- The top menu collapses into a **hamburger button**; tapping it opens the
  menu (My Planner / Calendar / Classes / Settings / Log out) as a list.
- The three feature cards on the Welcome page stack vertically.
- The weekly calendar's seven columns stack into a single day-by-day list.
- Forms become one column, full width, so every field is easy to tap.
- The planner list stays a single column at every size, so it does not change.

```
        Phone — My Planner
+------------------------------+
| Campus Hub            [ = ]  |
+------------------------------+
| My Planner                   |
| [ Due soon: HW 7 ]           |
| Class [ All          v ]     |
| Type  [ All          v ]     |
| [ Filter ]                   |
| [ + Add item ]               |
| To do (3)                    |
| ( ) CS-312 Homework 7        |
|     [Assignment] Fri 11:59p  |
| ( ) Team lift                |
|     [Activity] Today 8:00a   |
+------------------------------+
```

---

## 15. How the screens connect (navigation map)

```
Welcome (visitor) ---- Sign up ----+
       |                           |
       +---- Log in ---------------+--> My Planner (home)
                                           |   |   |
              +----------------------------+   |   +--> Item detail
              |                                |         |  ^        |
              v                                v         v  |        v
        Weekly calendar  <------------->  Add/Edit item form    Edit/Delete
              |
              +--> Event detail --> Add repeating event form

My Planner --> Classes --> Add class form / Drop (confirm)
My Planner --> Settings
Staff only:  --> Admin --> Student list --> Delete student (confirm)
```

Every page also carries the shared frame (Section 0), so My Planner, Calendar,
Classes and Settings are always one click away from anywhere in the app.

---

*Drawn from the production templates in `planner/templates/planner/`
(`base.html`, `welcome.html`, `signup.html`, `login.html`, `item_list.html`,
`item_detail.html`, `item_form.html`, `event_form.html`, `calendar_week.html`,
`course_list.html`, `course_form.html`, `settings.html`, `admin_students.html`,
and the three confirm-delete templates) and the routes in `planner/urls.py`.*
