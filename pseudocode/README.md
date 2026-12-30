Pseudocode for Functional Requirements 1 : User Registration and Login 

START

failedAttempts = 0
Get choice (Register/Login)

IF choice == "Register" THEN
    isValidInput = FALSE

    WHILE isValidInput == FALSE
        Get name, email, password

        IF email format is NOT valid OR length(password) < 8 THEN
            Print "Error"
        ELSE IF email already registered THEN
            Print "Email existed"
        ELSE
            isValidInput = TRUE
        END IF
    END WHILE

    Hash password and save new account
    Print "Success Register" and redirect to Login Page

ELSE (Login)
    isLoggedIn = FALSE

    WHILE isLoggedIn == FALSE AND failedAttempts < 3
        Get name, email, password

        IF credentials are correct THEN
            isLoggedIn = TRUE
            Create session and redirect to dashboard page
        ELSE
            failedAttempts = failedAttempts + 1

            IF failedAttempts >= 3 THEN
                Lock account for 10 minutes
                Print lock message
            ELSE
                Print "Login error"
            END IF
        END IF
    END WHILE
END IF

STOP

Pseudocode for Functional Requirements 2: Browse and Search Jobs

START

searchAgain = "Yes"

WHILE searchAgain == "Yes"
    Read keyword, location, salaryRange
    SEARCH database for active jobs matching keyword, location, and salaryRange

    IF matching jobs found THEN
        SORT results by newest posting date
        Print job list (title, company, location, salary)

        Read chooseJob
        IF chooseJob == "Yes" THEN
            Print job details and "Accept" button
            BREAK
        END IF
    ELSE
        Print "No jobs found"
    END IF

    Read searchAgain
END WHILE

STOP

Pseudocode for Functional Requirements 3: Submit Job Application

START

Read chooseJob

IF user NOT logged in THEN
    REDIRECT to login page
ELSE IF already applied for this job THEN
    Print "Already applied"
ELSE IF closing date has passed THEN
    Print "Application closed"
ELSE
    Read application form & upload resume

    WHILE required fields NOT complete OR file not valid
        Print error message
        Read application form and upload resume
    END WHILE

    SAVE application with status "submitted"
    SEND confirmation to applicant and notify employer
END IF

STOP

Pseudocode for Functional Requirements 4: Review Applications (Employer)

START

Read chosenJobPosting
RETRIEVE all applications for the job posting

IF applications are NOT found THEN
    Print "No application yet"
ELSE
    Print applicant list with status
    moreApplications = "Yes"

    WHILE moreApplications == "Yes"
        Read applicationSelected
        Print applicant details

        Read employerDecision
        IF employerDecision == "Approved" THEN
            status = "Approved"
        ELSE
            status = "Rejected"
        END IF

        SAVE status & send notification to applicant
        Read moreApplications
    END WHILE
END IF

STOP

Pseudocode for Functional Requirements 5: Track Application Status

START

RETRIEVE all applications for the job

IF applications are NOT found THEN
    Print "No application submitted yet"
ELSE
    Print job title, date, status

    IF there are unread notifications THEN
        Print notification & mark as read
    END IF

    Read selectApplication

    WHILE selectApplication == "Yes"
        Print submitted, approved, rejected
        Read selectApplication
    END WHILE
END IF

STOP
