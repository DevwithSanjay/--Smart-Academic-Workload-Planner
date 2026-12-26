# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## Smart Academic Workload Planner

**University:** SZABIST University Larkana  
**Department:** Computer Science  
**Course:** CSC3109 – Introduction to Software Engineering  
**Instructor:** Abdul Muqtadar  
**Project Type:** Semester Project  
**Version:** 1.0  
**Document Status:** Initial Version

---

# 1. Introduction

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of the Smart Academic Workload Planner.

The system is designed to help university students manage their academic workload across multiple courses. It will allow students to record courses, assignments, quizzes, examinations and other academic tasks.

The system will calculate task priorities, analyze workload, identify deadline conflicts and generate suggested study schedules based on available study hours.

## 1.2 Problem Statement

University students often manage multiple academic activities across different courses. These activities include assignments, quizzes, examinations, projects and presentations.

Simply recording tasks does not help students decide what to work on first, determine whether their workload is realistic or identify deadline conflicts.

Students need a system that can organize academic activities, prioritize important tasks, analyze available study time and recommend a suitable study schedule.

The Smart Academic Workload Planner aims to solve this problem through an organized academic planning application.

## 1.3 Project Objectives

The main objectives are:

1. Provide a centralized platform for managing academic courses and tasks.
2. Calculate task priority using urgency, importance and estimated effort.
3. Analyze daily and weekly academic workload.
4. Detect deadline and workload conflicts.
5. Generate suggested study schedules.
6. Manage task dependencies and prerequisites.
7. Monitor academic progress through analytics.
8. Provide secure multi-user authentication and authorization.
9. Maintain user data separately.
10. Verify application correctness through automated testing.

## 1.4 Intended Audience

This document is intended for:

- Project developers.
- Project instructor.
- University students.
- Software testers.
- Project evaluators.

# 2. Overall Description

## 2.1 Product Perspective

The Smart Academic Workload Planner is a locally running, multi-user academic planning application.

It follows a layered software architecture consisting of:

- Presentation Layer: Streamlit user interface.
- Authentication and Authorization Layer: User verification and access control.
- Application Services Layer: Academic planning and business logic.
- Data Access Layer: Database operations and data persistence.

SQLite will be used as the relational database.

## 2.2 Product Functions

The system will provide the following major functions:

- User registration and login.
- Course management.
- Academic task management.
- Task priority calculation.
- Daily and weekly workload analysis.
- Deadline and conflict detection.
- Automatic suggested study schedule generation.
- Task dependency management.
- Academic progress analytics.
- Secure logout and session management.

## 2.3 User Classes and Roles

### Student

The student is the primary user of the application.

Students can:

- Register and log in.
- Manage their academic courses.
- Create and manage tasks.
- Configure daily study availability.
- View task priorities.
- Analyze workload.
- View deadline conflicts.
- Generate study schedules.
- Track academic progress.
- Log out securely.

### Administrator

An administrator dashboard is optional according to the project architecture. The core application focuses on student workflows and user-owned data.

## 2.4 Operating Environment

The application will operate in the following environment:

- Operating System: Windows or other supported desktop operating systems.
- Programming Language: Python.
- User Interface: Streamlit.
- Database: SQLite.
- Authentication: JSON Web Tokens (JWT).
- Testing Framework: Pytest.
- Version Control: Git and GitHub.
- Continuous Integration: GitHub Actions.

## 2.5 Design and Implementation Constraints

1. The application must run locally on a student's computer.
2. SQLite will be used for local relational data storage.
3. Streamlit will be used for the presentation layer.
4. The application must implement JWT authentication and authorization.
5. Passwords must be stored using a suitable password-hashing function.
6. User-owned data must remain isolated.
7. Automated tests must use isolated test data.
8. GitHub Actions must execute automated tests.

## 2.6 Out of Scope

The following features are outside the project scope:

- CI/CD pipeline.
- Cloud deployment.
- Third-party API integration.
- Advanced AI/ML models or training.
- Mobile or web application deployment.
- Fully polished commercial product.

# 3. Functional Requirements

## FR-01: Task and Course Management

The system shall allow users to create, view, update and delete academic courses and tasks.

Each course should contain a course name and course code or equivalent identifier.

Each task should contain:

- Task title.
- Associated course.
- Due date.
- Importance (1–5 scale).
- Estimated effort in hours.
- Task status.

## FR-02: Smart Priority Management

The system shall calculate task priority using:

- Urgency (U).
- Importance (I).
- Estimated Effort (E).

The system shall calculate priority scores and display tasks in a useful order.

The priority calculation method must be documented and understandable.

## FR-03: Workload Analysis

The system shall calculate total estimated workload for a selected day or week.

It shall compare planned workload with the user's available study hours.

The system shall identify days or periods where planned workload exceeds available capacity.

## FR-04: Deadline and Conflict Detection

The system shall identify relevant academic planning problems, including:

- Overloaded study days.
- Multiple tasks due close together.
- Tasks with insufficient remaining preparation time.
- Dependencies that cannot be completed before dependent task deadlines.

## FR-05: Study Schedule Generation

The system shall generate a suggested study schedule using a documented and understandable scheduling heuristic.

The scheduling process shall consider:

- Task deadlines.
- Task priorities.
- Remaining estimated effort.
- Task dependencies.
- Daily study capacity.

The system shall not allocate more study hours than the configured daily capacity.

Tasks that cannot be scheduled must be reported rather than silently omitted.

## FR-06: Task Dependencies

The system shall allow users to define one or more prerequisite tasks.

A dependent task cannot be marked as completed while its prerequisites remain incomplete.

The system shall reject self-dependencies and prevent circular dependencies where dependency chains are supported.

## FR-07: Progress Analytics

The system shall display calculated academic progress indicators, including:

- Completed tasks.
- Pending tasks.
- Overdue tasks.
- Remaining estimated workload.
- Completion percentage.

All analytics must be derived from actual application data.

## FR-08: Account Registration and Login

The system shall allow users to register accounts and authenticate using valid credentials.

The system shall:

- Validate registration inputs.
- Prevent duplicate account identifiers.
- Verify login credentials.
- Store passwords using a suitable password-hashing function.
- Never store plaintext passwords.

## FR-09: JWT Authentication

The system shall issue a signed JSON Web Token after successful authentication.

The token shall contain documented claims, including:

- User ID or subject.
- Issue time.
- Expiration time.

The system shall validate token signatures and expiration on protected operations.

Missing, malformed, expired and invalid tokens must be handled safely.

## FR-10: Multiple Streamlit Dashboards

The system shall provide distinct Streamlit pages or views for authentication and relevant student workflows.

After login, navigation shall be appropriate to the authenticated user's role.

Dashboard data and actions must be protected through backend or service-level authorization checks.

## FR-11: Logout and Session Handling

The system shall provide a logout function.

On logout, the locally held authentication state and token shall be cleared.

The system shall define token expiration and re-authentication behavior.

Hiding a dashboard alone shall not be considered a valid logout operation.

# 4. Non-Functional Requirements

## NFR-01: Usability

Core workflows should be understandable and usable without specialist knowledge.

## NFR-02: Maintainability

The application shall separate presentation, business logic and data-access responsibilities.

## NFR-03: Modularity

Priority calculation, workload analysis, dependency validation, scheduling and reporting shall be logically separated.

## NFR-04: Reliability

The system shall validate inputs and handle missing, invalid, boundary and conflicting data safely.

## NFR-05: Data Integrity

The system shall preserve valid task relationships and enforce task status rules.

## NFR-06: Portability

The project shall provide clear instructions for running the application locally in a clean development environment.

## NFR-07: Traceability

Requirements shall be mapped to design elements, implementation modules and test cases.

## NFR-08: Privacy

The application shall prevent one user's data from being exposed to another user through dashboards, database queries, exports, errors or analytics.

# 5. Use Cases

## UC-01: User Registration

**Actor:** Student

**Description:** A student creates a new account.

**Precondition:** The student does not already have an account with the same account identifier.

**Main Flow:**
1. Student opens the registration page.
2. Student enters registration information.
3. System validates the input.
4. System checks for duplicate account identifiers.
5. System securely hashes the password.
6. System saves the new account.

**Postcondition:** A new user account is created.

## UC-02: User Login

**Actor:** Student

**Description:** A registered student logs into the application.

**Main Flow:**
1. Student enters login credentials.
2. System verifies credentials.
3. System issues a signed JWT.
4. Student accesses protected dashboard pages.

**Postcondition:** The student is authenticated.

## UC-03: Manage Courses

**Actor:** Student

**Main Flow:**
1. Student opens the courses page.
2. Student enters course details.
3. System validates the information.
4. System saves the course.
5. Student can view, update or delete their courses.

## UC-04: Manage Tasks

**Actor:** Student

**Main Flow:**
1. Student opens the task management page.
2. Student enters task details.
3. System validates the task.
4. System saves the task.
5. Student can update task status or other details.

## UC-05: Calculate Task Priority

**Actor:** Student

**Main Flow:**
1. Student creates or views academic tasks.
2. System calculates urgency, importance and effort.
3. System generates priority scores.
4. System displays tasks in priority order.

## UC-06: Analyze Workload

**Actor:** Student

**Main Flow:**
1. Student configures daily study availability.
2. Student selects a day or week.
3. System calculates total workload.
4. System compares workload with available capacity.
5. System displays overload warnings where necessary.

## UC-07: Generate Study Schedule

**Actor:** Student

**Main Flow:**
1. Student opens the schedule page.
2. System retrieves pending tasks.
3. System considers priority, deadlines, dependencies and daily capacity.
4. System generates suggested allocations.
5. System reports tasks that cannot be scheduled.

## UC-08: View Progress Analytics

**Actor:** Student

**Main Flow:**
1. Student opens the analytics page.
2. System retrieves the student's academic data.
3. System calculates completed, pending and overdue tasks.
4. System calculates completion percentage.
5. System displays progress indicators.

## UC-09: Logout

**Actor:** Student

**Main Flow:**
1. Student selects logout.
2. System clears local authentication state and token.
3. Student is redirected to the authentication page.

**Postcondition:** The user must authenticate again to access protected pages.

# 6. User Stories

1. As a student, I want to register an account so that I can manage my own academic information.
2. As a student, I want to add courses so that I can organize my subjects.
3. As a student, I want to add academic tasks so that I can track deadlines.
4. As a student, I want to see priority scores so that I know which task to complete first.
5. As a student, I want to analyze my workload so that I can avoid overloading my study days.
6. As a student, I want to detect deadline conflicts so that I can plan my time better.
7. As a student, I want to generate a study schedule so that I can organize my academic activities.
8. As a student, I want to manage prerequisites so that dependent tasks are completed in the correct order.
9. As a student, I want to view progress analytics so that I can monitor my academic performance.
10. As a student, I want secure login and logout so that my academic data remains protected.

# 7. Assumptions and Dependencies

## 7.1 Assumptions

1. Users have access to a computer capable of running Python.
2. Users can provide accurate course and task information.
3. Users will configure their available study hours.
4. Task importance will be provided using a 1–5 scale.
5. Estimated task effort will be entered in hours.
6. Users will maintain task status and prerequisite information.

## 7.2 Dependencies

- Python environment.
- Streamlit framework.
- SQLite database.
- JWT authentication library.
- Password-hashing library.
- Pytest testing framework.
- Git and GitHub.
- GitHub Actions.

# 8. Acceptance Criteria

The project will be considered acceptable when the following conditions are satisfied:

1. Users can register and log in with valid credentials.
2. Duplicate account identifiers are rejected.
3. Passwords are stored as hashes rather than plaintext.
4. JWT tokens are issued and validated correctly.
5. Invalid and expired tokens are rejected.
6. Users can perform course and task CRUD operations.
7. One user's records cannot be accessed by another user.
8. Task priority is calculated using urgency, importance and estimated effort.
9. Daily and weekly workload is calculated correctly.
10. Workload exceeding available capacity is identified.
11. Deadline and dependency conflicts are detected.
12. Suggested schedules respect daily study capacity.
13. Unscheduled tasks are reported.
14. Incomplete prerequisites prevent dependent task completion.
15. Analytics reflect actual stored application data.
16. Logout clears authentication state.
17. Unit and integration tests execute successfully.
18. GitHub Actions runs automated tests on pushes and pull requests.
19. Demo data includes two users, each with 6–7 courses and 8–12 tasks per course.
20. Users can enter their own academic data.

# 9. Traceability

The following table maps the major requirements to their planned implementation and testing areas.

| Requirement | Planned Module | Planned Test |
|---|---|---|
| FR-01 | Course and Task Services | Course and Task Tests |
| FR-02 | Priority Service | Priority Tests |
| FR-03 | Workload Service | Workload Tests |
| FR-04 | Conflict Service | Conflict Tests |
| FR-05 | Schedule Service | Schedule Tests |
| FR-06 | Dependency Service | Dependency Tests |
| FR-07 | Analytics Service | Analytics Tests |
| FR-08 | Authentication Service | Authentication Tests |
| FR-09 | Authentication Service | Token Tests |
| FR-10 | Streamlit Pages and Authorization Service | Authorization Tests |
| FR-11 | Authentication and Session Handling | Logout Tests |

Non-functional requirements will also be verified through appropriate design reviews, testing and project documentation.

# 10. Conclusion

The Smart Academic Workload Planner aims to provide students with an organized and secure way to manage academic activities.

By combining task management, priority calculation, workload analysis, conflict detection, study scheduling and progress analytics, the application will help students make better academic planning decisions.

The system will be developed using a modular architecture and verified through unit testing, integration testing and a Continuous Integration pipeline using GitHub Actions.

---

**End of Software Requirements Specification (SRS)**