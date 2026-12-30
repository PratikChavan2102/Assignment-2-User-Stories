# Set B: Acceptance Criteria

## Project Name
Student Activity Management System

Acceptance criteria are written using the Given–When–Then framework to define clear and testable conditions for each user story.

### US-1: Student Registration

- **Given:** The student is on the registration page.
- **When:** The student enters valid details and submits the form.
- **Then:** The system should create a new student account and display a registration success message.

### US-2: Student Login

- **Given:** The student has a registered account.
- **When:** The student enters the correct email and password.
- **Then:** The system should log in the student and open the student dashboard.

### US-3: View Upcoming Events

- **Given:** The student is logged in.
- **When:** The student opens the events page.
- **Then:** The system should display a list of upcoming cultural and sports events.

### US-4: Event Registration

- **Given:** The student is logged in and an event is open for registration.
- **When:** The student clicks the Register button.
- **Then:** The system should save the registration and display a confirmation message.

### US-5: Add New Events

- **Given:** The admin is logged in.
- **When:** The admin enters valid event details and submits the form.
- **Then:** The system should save the new event and display it in the events list.

### US-6: Approve Student Participation

- **Given:** A student has submitted an event registration request.
- **When:** The admin approves the request.
- **Then:** The system should update the participation status to Approved.

### US-7: View Participation Reports

- **Given:** The faculty coordinator is logged in.
- **When:** The coordinator opens the participation reports section.
- **Then:** The system should display student participation details.

### US-8: Manage Student Accounts

- **Given:** The admin is logged in.
- **When:** The admin updates or disables a student account.
- **Then:** The system should save the changes and display the updated account information.

### US-9: Review Event Performance
- **Given:** Event participation data is available.
- **When:** Management opens the event performance section.
- **Then:** The system should display event participation reports to evaluate event performance.

### US-10: Test System Functionality

- **Given:** The system is ready for testing.
- **When:** The system tester executes test cases for different functionalities.
- **Then:** The system should display expected results and report any identified defects.
