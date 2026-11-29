# Campus Hub - Detailed Design Document

## 1. System Architecture

Our application uses Python and Django for the backend, HTML and CSS for the frontend, and SQLite to store data. We use Django's Model-View-Template (MVT) architecture.

- Models handle the data stored in the database.
- Controllers handle requests from the user and coordinate application operations.
- Templates display information on the website.
- Commands, factories and services handle specific tasks within the application.

When a student performs an action, such as adding an assignment, Django routes the request to the appropriate controller. The application processes the request, updates the database when needed and displays the result to the student.

## 2. Module Design

### Account Management

- Allows students to register, log in and log out.
- Uses the account controller and the User and Student models.
- Takes account information from the user and either creates an account, starts a session or returns an error.

### Course Management

- Allows students to add, view and drop courses.
- Uses the course controller, Course model and course commands.
- Takes course information and updates the student's course list. Dropping a course also removes its associated items.

### Planner Management

- Allows students to add, edit, delete and complete planner items.
- Uses the item controller, Item model and item commands.
- Updates the student's planner based on their input and allows them to undo their most recent undoable action.

### Item Factory

- Creates different types of planner items, such as assignments and tests.
- Uses item creators and a factory registry to select the correct item type.
- Checks the information entered by the student and applies the appropriate validation rules and default values.

### Repeating Events

- Allows students to create activities that occur more than once.
- Uses the event controller, RepeatingEvent model and event commands.
- Takes a date range, weekdays and times to create recurring events. Students can edit a series or delete individual or all occurrences.

### Calendar and Filtering

- Displays the student's weekly schedule.
- Uses WeekCalendar, ItemFilter and the calendar controller.
- Allows students to filter items by course, type and completion status, or select a different week to view.

### Reminders

- Allows students to turn reminder emails on or off.
- Uses DailyReminderJob, EmailService and the settings controller.
- Uses student preferences and planner data to generate reminders for upcoming and overdue incomplete items.

### Administration

- Allows authorized staff to search, view and delete student accounts.
- Uses the Administrator component and admin controller.
- Returns student information or confirms account deletion based on the administrator's request.

## 3. Database Design

The application uses five main database models:

- **User:** Stores account information and hashed passwords.
- **Student:** Connects a user to their planner and reminder settings.
- **Course:** Stores course names, codes and colors.
- **Item:** Stores assignments, tests and other individual planner items.
- **RepeatingEvent:** Stores information about recurring activities, including dates and times.

A student can have multiple courses, items and repeating events. Items and events can also be linked to a course. Administrators use staff accounts rather than having their own database table.

## 4. Design Patterns

- **Command Pattern:** We use this pattern to separate actions such as adding, editing, deleting and completing items. It also makes it possible to undo the most recent undoable action.
- **Factory Method Pattern:** We use this pattern to create different types of planner items. Each type has its own rules. For example, a test requires a time, while an assignment can default to 11:59 PM.
- **Dependency Injection:** The reminder service can use a substitute email service during testing so that real emails do not need to be sent.

## 5. Unit Test Plans

We use Django's testing framework to check that the individual parts of the application work correctly. Some tests also check how controllers and other components work together. The following test plans group related tests by module.

### Basic Functionality

- **Test 1:** Test date and time parsing, saving database records and loading the home page. Expected result: valid values are processed, records are saved and the page loads.

### Account Management

- **Test 2:** Register with valid information. Expected result: an account is created, the password is hashed and the student is logged in.
- **Test 3:** Try a duplicate email, short or mismatched passwords, and an incorrect login password. Expected result: invalid requests are rejected.
- **Test 4:** Log in and log out. Expected result: a session is created and then ended.

### Course Management

- **Test 5:** Add a valid course and try adding one without a name. Expected result: the valid course is saved and the invalid one is rejected.
- **Test 6:** Drop a course with linked items and try dropping another student's course. Expected result: the student's own course and linked items are removed, but unauthorized deletion is prevented.

### Item Factory

- **Test 7:** Create each supported item type and omit the time for an assignment or project. Expected result: the correct type is created and the applicable default time is 11:59 PM.
- **Test 8:** Enter missing required fields, an unknown item type or an invalid time range. Expected result: validation fails and no invalid item is saved.

### Planner Management

- **Test 9** Add, edit, delete and complete planner items. Expected result: the records and completion status update correctly.
- **Test 10:** Undo adding, editing, deleting, completing or bulk deleting items. Expected result: the previous state is restored and the same action cannot be undone twice.
- **Test 11** Try accessing another student's item or viewing the list without logging in. Expected result: unauthorized access is prevented.

### Calendar and Filtering

- **Test 12** Filter items by course and type, hide completed items and clear filters. Expected result: matching items are displayed and clearing filters restores the full list.
- **Test 13:** Navigate between weeks and view scheduled items. Expected result: the calendar displays seven days starting on Sunday, with items on their correct dates.

### Repeating Events

- **Test 14** Create an event with selected weekdays and a date range. Expected result: occurrences appear only on valid dates, including in the calendar.
- **Test 15** Edit a series, delete one occurrence and delete an entire series. Expected result: only the intended occurrences are changed or removed.

### Reminders

- **Test 16** Turn reminders on and off and generate messages for upcoming items. Expected result: preferences are saved and messages for opted-in students contain only their own eligible items.
- **Test 17** Generate a reminder when no items are due and simulate an email failure. Expected result: an empty-schedule message is generated and a failed send is not counted as successful.

### Administration

- **Test 18** List, search and delete student accounts. Expected result: the correct results are displayed and deleting a student removes associated data.
- **Test 19** Try accessing administrator pages from a regular student account. Expected result: access is denied.

### Running the Tests

With the virtual environment activated, run the following command from the project folder:

```bash
python manage.py test planner.tests
```

The source version used for this document contains 93 test methods across 11 test files. The plans above summarize those tests. All tests should pass before the application is considered ready. Results still need to be recorded after running the tests.

## 7. Conclusion

We separated Campus Hub into different modules to make the application easier to develop, maintain and test. The test plans help us check that each feature works as expected and that students can only access their own information. Currently, reminder emails use the development console backend. Automatic delivery of real emails would require a production email backend and a scheduler.
