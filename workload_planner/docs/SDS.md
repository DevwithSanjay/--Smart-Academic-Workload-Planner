# SOFTWARE DESIGN SPECIFICATION (SDS)

## Smart Academic Workload Planner

**University:** SZABIST University Larkana  
**Department:** Computer Science  
**Course:** CSC3109 – Introduction to Software Engineering  
**Instructor:** Abdul Muqtadar  
**Version:** 1.0  
**Document Status:** Initial Design

---

# 1. Introduction

## 1.1 Purpose

The purpose of this Software Design Specification is to describe the technical design and architecture of the Smart Academic Workload Planner.

This document explains how the requirements defined in the SRS will be implemented through software modules, database structures, system architecture, algorithms and interactions between different components.

## 1.2 System Overview

The Smart Academic Workload Planner is a locally running, multi-user academic planning application.

It will help students manage courses, academic tasks, deadlines, study availability and academic progress.

The application will use Python for business logic, Streamlit for the user interface and SQLite for data storage.

## 1.3 Design Goals

The main design goals are:

1. Modularity.
2. Maintainability.
3. Data integrity.
4. User data privacy.
5. Reliable authentication.
6. Accurate workload calculations.
7. Understandable scheduling algorithms.
8. Easy testing and future modification.

# 2. System Architecture

## 2.1 Architectural Style

The application will follow a layered architecture.

The architecture separates presentation, authentication, authorization, application services and database access responsibilities.

## 2.2 Architecture Layers

### 2.2.1 Presentation Layer

Technology: Streamlit.

Responsibilities:

- Display login and registration pages.
- Display student dashboard.
- Provide course management interface.
- Provide task management interface.
- Display workload analysis.
- Display suggested study schedules.
- Display academic analytics.

### 2.2.2 Authentication Service

Responsibilities:

- Register new users.
- Verify login credentials.
- Hash passwords.
- Generate signed JWT tokens.
- Validate JWT signatures.
- Check token expiration.
- Handle invalid authentication attempts.

### 2.2.3 Authorization Layer

Responsibilities:

- Verify authenticated user identity.
- Check access permissions.
- Verify resource ownership.
- Prevent unauthorized access to other users' data.
- Protect dashboard actions and data operations.

### 2.2.4 Application Services Layer

This layer contains the main business logic.

Modules include:

- Course Service.
- Task Service.
- Priority Service.
- Workload Service.
- Conflict Detection Service.
- Dependency Service.
- Schedule Service.
- Analytics Service.

### 2.2.5 Data Access Layer

Responsibilities:

- Connect to SQLite.
- Insert records.
- Retrieve records.
- Update records.
- Delete records.
- Apply user ownership filters.
- Maintain database relationships.

## 2.3 Architecture Diagram

```mermaid
flowchart TD
    A[Student] --> B[Streamlit Presentation Layer]
    B --> C[Authentication Service]
    C --> D[Authorization Layer]
    D --> E[Application Services]

    E --> F[Course Service]
    E --> G[Task Service]
    E --> H[Priority Service]
    E --> I[Workload Service]
    E --> J[Conflict Service]
    E --> K[Dependency Service]
    E --> L[Schedule Service]
    E --> M[Analytics Service]

    F --> N[Repositories / Data Access]
    G --> N
    H --> N
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N

    N --> O[(SQLite Database)]
```

# 3. Module Design

## 3.1 Main Application Module

**File:** app.py

Responsibilities:

- Initialize the Streamlit application.
- Initialize the database.
- Display authentication interface.
- Manage application navigation.
- Connect presentation pages with application services.

## 3.2 Configuration Module

**File:** config.py

Responsibilities:

- Define application settings.
- Configure database location.
- Read authentication configuration.
- Load environment variables.

## 3.3 Database Module

**Files:**
- database/db.py
- database/schema.sql
- database/seed_data.py

Responsibilities:

- Establish database connections.
- Create database tables.
- Initialize the database.
- Insert demonstration data.
- Maintain database structure.

## 3.4 Authentication Module

**File:** services/auth_service.py

Responsibilities:

- User registration.
- Password hashing.
- Password verification.
- Login validation.
- JWT generation.
- JWT validation.
- Token expiration handling.

## 3.5 Authorization Module

**File:** services/authorization_service.py

Responsibilities:

- Verify the current user.
- Check record ownership.
- Protect user-specific operations.
- Reject unauthorized requests.

## 3.6 Course Service

**File:** services/course_service.py

Responsibilities:

- Create courses.
- Retrieve courses.
- Update courses.
- Delete courses.
- Ensure course ownership.

## 3.7 Task Service

**File:** services/task_service.py

Responsibilities:

- Create academic tasks.
- Retrieve tasks.
- Update task information.
- Delete tasks.
- Update task status.
- Validate task information.

## 3.8 Priority Service

**File:** services/priority_service.py

Responsibilities:

- Calculate task urgency.
- Evaluate task importance.
- Evaluate estimated effort.
- Generate priority scores.
- Sort pending tasks.

## 3.9 Workload Service

**File:** services/workload_service.py

Responsibilities:

- Calculate daily workload.
- Calculate weekly workload.
- Retrieve study availability.
- Compare workload with available capacity.
- Generate overload warnings.

## 3.10 Conflict Detection Service

**File:** services/conflict_service.py

Responsibilities:

- Identify overloaded days.
- Identify closely spaced deadlines.
- Detect insufficient preparation time.
- Identify dependency deadline conflicts.

## 3.11 Dependency Service

**File:** services/dependency_service.py

Responsibilities:

- Create task dependencies.
- Validate prerequisites.
- Prevent self-dependencies.
- Detect circular dependencies.
- Prevent completion when prerequisites remain incomplete.

## 3.12 Schedule Service

**File:** services/schedule_service.py

Responsibilities:

- Retrieve pending tasks.
- Sort tasks according to priority and deadline.
- Consider prerequisites.
- Allocate study hours.
- Respect daily study capacity.
- Report unscheduled tasks.

## 3.13 Analytics Service

**File:** services/analytics_service.py

Responsibilities:

- Count completed tasks.
- Count pending tasks.
- Count overdue tasks.
- Calculate remaining workload.
- Calculate completion percentage.

# 4. UML Diagrams

## 4.1 Use Case Diagram

The primary actor is the Student.

```mermaid
flowchart TD
    S[Student]

    S --> A[Register Account]
    S --> B[Login]
    S --> C[Manage Courses]
    S --> D[Manage Tasks]
    S --> E[Calculate Priority]
    S --> F[Analyze Workload]
    S --> G[Detect Conflicts]
    S --> H[Generate Schedule]
    S --> I[Manage Dependencies]
    S --> J[View Analytics]
    S --> K[Logout]
```

## 4.2 Class Diagram

```mermaid
classDiagram
    class User {
        +int user_id
        +string username
        +string password_hash
        +register()
        +login()
        +logout()
    }

    class Course {
        +int course_id
        +int user_id
        +string course_name
        +string course_code
    }

    class Task {
        +int task_id
        +int course_id
        +int user_id
        +string title
        +date due_date
        +int importance
        +float estimated_effort
        +string status
    }

    class Availability {
        +int availability_id
        +int user_id
        +string day
        +float available_hours
    }

    class TaskDependency {
        +int dependency_id
        +int prerequisite_task_id
        +int dependent_task_id
    }

    User "1" --> "*" Course
    User "1" --> "*" Task
    User "1" --> "*" Availability
    Course "1" --> "*" Task
    Task "1" --> "*" TaskDependency
```

## 4.3 Sequence Diagram: User Login

```mermaid
sequenceDiagram
    actor Student
    participant UI as Streamlit
    participant Auth as Authentication Service
    participant DB as SQLite Database

    Student->>UI: Enter username and password
    UI->>Auth: Submit credentials
    Auth->>DB: Find user account
    DB-->>Auth: Return account information
    Auth->>Auth: Verify password hash

    alt Valid credentials
        Auth->>Auth: Generate signed JWT
        Auth-->>UI: Return JWT
        UI-->>Student: Display dashboard
    else Invalid credentials
        Auth-->>UI: Authentication failed
        UI-->>Student: Display error message
    end
```

## 4.4 Sequence Diagram: Task Creation

```mermaid
sequenceDiagram
    actor Student
    participant UI as Streamlit
    participant Auth as Authorization Service
    participant TS as Task Service
    participant DB as SQLite

    Student->>UI: Enter task information
    UI->>Auth: Verify token and ownership
    Auth-->>UI: Authorization result
    UI->>TS: Submit task information
    TS->>TS: Validate task fields
    TS->>DB: Save task with user ID
    DB-->>TS: Confirm insertion
    TS-->>UI: Return saved task
    UI-->>Student: Display success message
```

# 5. Database Design

## 5.1 Database Technology

The system will use SQLite as its relational database.

SQLite is suitable because the application runs locally and requires persistent structured storage without a separate database server.

## 5.2 Database Tables

### 5.2.1 Users Table

| Field | Data Type | Description |
|---|---|---|
| user_id | INTEGER | Primary key |
| username | TEXT | Unique username |
| password_hash | TEXT | Hashed password |
| created_at | TEXT | Account creation date |

### 5.2.2 Courses Table

| Field | Data Type | Description |
|---|---|---|
| course_id | INTEGER | Primary key |
| user_id | INTEGER | Foreign key |
| course_name | TEXT | Course name |
| course_code | TEXT | Course identifier |

### 5.2.3 Tasks Table

| Field | Data Type | Description |
|---|---|---|
| task_id | INTEGER | Primary key |
| user_id | INTEGER | Foreign key |
| course_id | INTEGER | Foreign key |
| title | TEXT | Task title |
| due_date | TEXT | Deadline |
| importance | INTEGER | Importance from 1–5 |
| estimated_effort | REAL | Estimated hours |
| status | TEXT | Pending or completed |

### 5.2.4 Availability Table

| Field | Data Type | Description |
|---|---|---|
| availability_id | INTEGER | Primary key |
| user_id | INTEGER | Foreign key |
| day | TEXT | Study day |
| available_hours | REAL | Available study hours |

### 5.2.5 Task Dependencies Table

| Field | Data Type | Description |
|---|---|---|
| dependency_id | INTEGER | Primary key |
| prerequisite_task_id | INTEGER | Prerequisite task |
| dependent_task_id | INTEGER | Dependent task |

## 5.3 Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ COURSES : owns
    USERS ||--o{ TASKS : owns
    USERS ||--o{ AVAILABILITY : configures
    COURSES ||--o{ TASKS : contains
    TASKS ||--o{ TASK_DEPENDENCIES : prerequisite
    TASKS ||--o{ TASK_DEPENDENCIES : dependent

    USERS {
        int user_id PK
        string username
        string password_hash
        string created_at
    }

    COURSES {
        int course_id PK
        int user_id FK
        string course_name
        string course_code
    }

    TASKS {
        int task_id PK
        int user_id FK
        int course_id FK
        string title
        string due_date
        int importance
        float estimated_effort
        string status
    }

    AVAILABILITY {
        int availability_id PK
        int user_id FK
        string day
        float available_hours
    }

    TASK_DEPENDENCIES {
        int dependency_id PK
        int prerequisite_task_id FK
        int dependent_task_id FK
    }
```

## 5.4 Database Relationships

1. One user can own multiple courses.
2. One user can own multiple tasks.
3. One course can contain multiple tasks.
4. One user can configure availability for multiple days.
5. A task can have multiple prerequisite relationships.
6. Every user-owned record must be associated with its owner.

# 6. Authentication Design

## 6.1 Registration Process

1. User enters username and password.
2. System validates the input.
3. System checks for duplicate usernames.
4. Password is hashed using a suitable password-hashing function.
5. User information is saved in SQLite.

## 6.2 Login Process

1. User enters credentials.
2. System retrieves the account.
3. Password hash is verified.
4. System generates a signed JWT.
5. JWT is stored in the application's authentication state.
6. User can access protected workflows.

## 6.3 JWT Structure

The JWT will contain documented claims:

- Subject (user ID).
- Issued-at timestamp.
- Expiration timestamp.

The signing secret will be stored in environment configuration and will not be committed to GitHub.

## 6.4 Token Validation

The application will reject:

- Missing tokens.
- Malformed tokens.
- Expired tokens.
- Invalid-signature tokens.

# 7. Authorization and Data Ownership Design

Every user-owned database operation must verify ownership.

For example, when User A requests a task, the system will retrieve the task using both its task ID and authenticated user ID.

Conceptually:

```sql
SELECT *
FROM tasks
WHERE task_id = ?
AND user_id = ?;
```

The same ownership condition must apply to:

- Course retrieval.
- Task retrieval.
- Task updates.
- Task deletion.
- Analytics.
- Workload calculations.
- Schedule generation.

This prevents one student from accessing another student's academic records.

# 8. Key Algorithms

## 8.1 Task Priority Algorithm

The system will calculate task priority using urgency, importance and estimated effort.

For the initial design, the following transparent heuristic is proposed:

- Urgency (U): A normalized value from 1 to 5 based on the remaining time before the deadline.
- Importance (I): User-provided importance from 1 to 5.
- Effort (E): Estimated effort normalized to a value from 1 to 5.

Priority Score:

**Priority = (0.50 × U + 0.30 × I + 0.20 × E) × 20**

Higher scores indicate higher priority.

The weights are initial design choices and will be validated through implementation and tests.

## 8.2 Workload Calculation Algorithm

1. Retrieve tasks for the selected period.
2. Calculate total estimated effort.
3. Retrieve available study hours.
4. Compare total workload with available capacity.
5. Display workload and overload warnings.

Formula:

**Total Workload = Sum of Estimated Task Hours**

**Overload = Total Workload − Available Hours**

If overload is greater than zero, the system displays a warning.

## 8.3 Study Schedule Generation Algorithm

The system will use a priority-based greedy scheduling heuristic.

Steps:

1. Retrieve pending tasks.
2. Exclude tasks that are already completed.
3. Calculate priority scores.
4. Sort tasks by descending priority and earlier deadline.
5. Check prerequisite completion.
6. Retrieve available daily study hours.
7. Allocate task hours without exceeding daily capacity.
8. Continue until task effort is allocated or available capacity is exhausted.
9. Report tasks that cannot be fully scheduled.

The algorithm must never silently omit unscheduled tasks.

## 8.4 Dependency Validation Algorithm

1. Retrieve prerequisite tasks.
2. Check whether prerequisites are completed.
3. Reject completion if prerequisites remain incomplete.
4. Reject self-dependencies.
5. Detect circular relationships before saving dependencies.
6. Allow dependent task completion when prerequisites are satisfied.

# 9. Error Handling and Validation

The system will validate:

- Empty task titles.
- Invalid due dates.
- Importance outside the 1–5 range.
- Zero or negative estimated effort.
- Invalid study availability.
- Duplicate usernames.
- Invalid login credentials.
- Invalid JWT tokens.
- Unauthorized record access.
- Circular dependencies.

Appropriate error messages will be displayed without exposing sensitive information.

# 10. Design Decisions

| Decision | Reason |
|---|---|
| Python | Main application programming language |
| Streamlit | Required presentation framework |
| SQLite | Local relational database |
| JWT | Authentication token mechanism |
| Password hashing | Secure password storage |
| Layered architecture | Separation of responsibilities |
| Modular services | Easier testing and maintenance |
| Pytest | Automated testing |
| GitHub Actions | Continuous Integration |

# 11. Conclusion

The Smart Academic Workload Planner will use a modular layered architecture to provide secure academic planning functionality.

The design separates presentation, authentication, authorization, business logic and database access.

The proposed algorithms will calculate task priorities, analyze workload, identify conflicts and generate study schedules while respecting task dependencies and available study capacity.

The design will be implemented and verified through automated unit and integration testing.

---

**End of Software Design Specification (SDS)**