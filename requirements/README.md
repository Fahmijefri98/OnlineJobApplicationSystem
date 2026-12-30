2.	FUNCTIONAL REQUIREMENTS

This section describes the five functional requirements. Each one has a description, a flowchart and pseudocode.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2.1	Functional Requirements 1 : User Registration and Login

Users can register a new account and log in.

FR1.1 – Email format must be valid and the password must have at least 8 characters or more.

FR1.2 – Email that registered already cannot be used again.

FR1.3 – Passwords  are saved in secret code form, not as plain text.

FR1.4 – Name, Email and password checked to do login.

FR1.5 – After 3 failed login attempts, the account is locked for 10 minutes.

FR1.6 – When login session is success, a session is created and user goes to dashboard.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2.2	Functional Requirements 2 : Browse and Search Jobs

Job finder can search for jobs and view the details.

FR2.1 – Can search by using keyword, location, and salary range.

FR2.2 – Only active job posting are shown.

FR2.3 – Results are sorted, by newest first and show title, company, location, and salary.

FR2.4 – If nothing matches the search, “No jobs found” display and user can search again.

FR2.5 – Selecting a job displays its full details and an “Accept” option.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2.3	Functional Requirements 3 : Submit Job Application

A logged in job finder can apply for a job by filling in a form and uploading the resume.

FR3.1 – A user that not logged in will sent to login page.

FR3.2 – Same user cannot apply twice for the same job.

 FR3.3 – Applications are closed after the closing date.

FR3.4 – All requireds fields must be filled in.

FR3.5 – The resume must be in PDF or DOCX file.

FR3.6 – A valid application is saved with “Submitted” status.

FR3.7 – The applicant gets a confirmation and the employer is notified.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2.4	Functional Requirements 4 : Review Applications ( Employer )

Employers can review the applications for their job posting and decide on each one.

FR4.1 – Applications are listed with their current status.

FR4.2 – Selecting an application shows the applicant details and resume.

FR4.3 – The employer can Approve and Reject the application.

FR4.4 – The new status is saved and the applicant is notified.

FR4.5 – If there are no applications, "No applications yet" is display.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2.5	Functional Requirements 5 : Track Application Status

Job finders can check the status of their applications.

FR5.1 – Applications are listed with job title, date and current status.

FR5.2 – Unread notifications are shown and marked as read.

FR5.3 – Selecting a application shows it status history with dates.

FR5.4 – If the user has not applied for any job, "No applications submitted yet" is shown.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
