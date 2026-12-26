# SOFTWARE TEST SPECIFICATION (STS)

## Smart Academic Workload Planner

**University:** SZABIST University Larkana  
**Department:** Computer Science  
**Course:** CSC3109 – Introduction to Software Engineering  
**Instructor:** Abdul Muqtadar  
**Version:** 1.0  
**Document Status:** Initial Test Plan

---

# 1. Introduction

## 1.1 Purpose

The purpose of this Software Test Specification is to define the testing strategy, test cases, expected results, test data and requirements traceability for the Smart Academic Workload Planner.

The document describes how the application's functionality, security, data integrity and reliability will be verified.

## 1.2 Scope

Testing will cover:

- User registration and login.
- Password hashing and JWT validation.
- Authorization and data ownership.
- Course and task management.
- Priority calculation.
- Workload calculation.
- Conflict detection.
- Task dependencies.
- Study schedule generation.
- Academic analytics.
- Integration between application modules.

## 1.3 Testing Objectives

1. Verify that implemented requirements work correctly.
2. Identify incorrect calculations and invalid behavior.
3. Verify authentication and authorization.
4. Prevent unauthorized access to user records.
5. Verify database persistence.
6. Verify schedule and workload constraints.
7. Ensure application modules work together correctly.

# 2. Test Strategy

## 2.1 Unit Testing

Unit testing verifies individual functions and services independently.

The following modules will be tested:

- Authentication Service.
- Authorization Service.
- Priority Service.
- Workload Service.
- Conflict Detection Service.
- Dependency Service.
- Schedule Service.
- Analytics Service.

**Testing Framework:** Pytest.

## 2.2 Integration Testing

Integration testing verifies that multiple application modules work together correctly.

Examples include:

- Registration followed by login.
- Login followed by protected dashboard access.
- Course creation followed by task creation.
- Task creation followed by priority calculation.
- Task persistence followed by retrieval.
- Dependency validation followed by task completion.
- Schedule generation using saved tasks and availability.

## 2.3 Security Testing

Security testing will verify:

- Passwords are not stored as plaintext.
- Invalid credentials are rejected.
- Missing JWT tokens are rejected.
- Expired JWT tokens are rejected.
- Invalid-signature tokens are rejected.
- Users cannot access other users' records.
- Protected operations require valid authentication.

## 2.4 Continuous Integration Testing

GitHub Actions will execute automated tests when code is pushed or a pull request is created.

The workflow will:

1. Check out the repository.
2. Set up Python.
3. Install dependencies.
4. Configure an isolated test environment.
5. Execute automated tests.
6. Report test results.

A test-only JWT secret will be provided through CI configuration and will never be committed as a real secret.

# 3. Test Environment

| Component | Technology |
|---|---|
| Operating System | Windows |
| Programming Language | Python |
| User Interface | Streamlit |
| Database | SQLite |
| Testing Framework | Pytest |
| Version Control | Git |
| Repository Hosting | GitHub |
| CI Tool | GitHub Actions |

# 4. Test Data

Testing will use isolated test data so automated tests do not damage the demonstration database.

## 4.1 Sample Users

| User ID | Username | Purpose |
|---|---|---|
| 1 | test_student_a | User A testing |
| 2 | test_student_b | User B testing |

Test passwords will be temporary values used only within the test environment.

## 4.2 Sample Courses

| Course ID | User ID | Course Name |
|---|---|---|
| 1 | 1 | Introduction to Software Engineering |
| 2 | 1 | Database Systems |
| 3 | 2 | Programming Fundamentals |

## 4.3 Sample Tasks

| Task | Importance | Estimated Effort | Status |
|---|---:|---:|---|
| Assignment 1 | 5 | 3 hours | Pending |
| Quiz Preparation | 3 | 2 hours | Pending |
| Project Report | 4 | 5 hours | Pending |
| Completed Assignment | 2 | 2 hours | Completed |

## 4.4 Sample Availability

| Day | Available Hours |
|---|---:|
| Monday | 3 |
| Tuesday | 4 |
| Wednesday | 2 |
| Thursday | 3 |
| Friday | 4 |

# 5. Unit Test Cases

## 5.1 Authentication Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-AUTH-01 | Register with valid information | Account created |
| UT-AUTH-02 | Register using an existing username | Registration rejected |
| UT-AUTH-03 | Login using correct credentials | Login successful |
| UT-AUTH-04 | Login using incorrect password | Login rejected |
| UT-AUTH-05 | Verify stored password | Password hash is verified correctly |
| UT-AUTH-06 | Generate JWT | Valid claims and expiration are included |

## 5.2 Token Validation Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-TOKEN-01 | Validate a valid token | Token accepted |
| UT-TOKEN-02 | Validate a missing token | Access rejected |
| UT-TOKEN-03 | Validate a malformed token | Access rejected |
| UT-TOKEN-04 | Validate an expired token | Access rejected |
| UT-TOKEN-05 | Validate an invalid-signature token | Access rejected |

## 5.3 Authorization Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-AUTHZ-01 | Student accesses their own record | Access allowed |
| UT-AUTHZ-02 | Student accesses another user's record | Access rejected |
| UT-AUTHZ-03 | Student updates another user's task | Update rejected |
| UT-AUTHZ-04 | Student deletes another user's course | Deletion rejected |
| UT-AUTHZ-05 | Access protected operation without authentication | Access rejected |

## 5.4 Priority Calculation Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-PRI-01 | Calculate priority using normal values | Valid score returned |
| UT-PRI-02 | Calculate priority using minimum values | Valid minimum-range score |
| UT-PRI-03 | Calculate priority using maximum values | Valid maximum-range score |
| UT-PRI-04 | Provide importance below allowed range | Validation error |
| UT-PRI-05 | Provide importance above allowed range | Validation error |
| UT-PRI-06 | Provide negative estimated effort | Validation error |

## 5.5 Workload Calculation Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-WORK-01 | Calculate total task effort | Correct total returned |
| UT-WORK-02 | Workload exceeds available hours | Overload identified |
| UT-WORK-03 | Workload is within available hours | No overload identified |
| UT-WORK-04 | Calculate workload with no tasks | Total workload is zero |
| UT-WORK-05 | Available study hours are zero | Capacity warning generated |

## 5.6 Dependency Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-DEP-01 | Complete task with incomplete prerequisite | Completion rejected |
| UT-DEP-02 | Complete task with completed prerequisite | Completion allowed |
| UT-DEP-03 | Create self-dependency | Dependency rejected |
| UT-DEP-04 | Create circular dependency | Dependency rejected |

## 5.7 Schedule Generation Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-SCH-01 | Generate schedule using available capacity | Schedule generated |
| UT-SCH-02 | Check daily allocated hours | Capacity is not exceeded |
| UT-SCH-03 | Check task allocations | Allocation does not exceed remaining effort |
| UT-SCH-04 | Schedule dependent tasks | Dependency rules respected |
| UT-SCH-05 | Task cannot fit available capacity | Task reported as unschedulable |
| UT-SCH-06 | Generate schedule with no pending tasks | Empty schedule returned |

## 5.8 Analytics Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| UT-ANA-01 | Count completed tasks | Correct completed count |
| UT-ANA-02 | Count pending tasks | Correct pending count |
| UT-ANA-03 | Count overdue tasks | Correct overdue count |
| UT-ANA-04 | Calculate completion percentage | Correct percentage returned |
| UT-ANA-05 | Calculate analytics without tasks | Zero-safe results returned |

# 6. Integration Test Cases

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| IT-01 | Register a user and log in | User receives a valid JWT |
| IT-02 | Access a protected workflow after login | Access granted |
| IT-03 | Create a course and retrieve it | Course is saved and retrieved |
| IT-04 | User A creates a task and retrieves it | User A can access the task |
| IT-05 | User B attempts to retrieve User A's task | Access rejected |
| IT-06 | User B attempts to update User A's task | Update rejected |
| IT-07 | User B attempts to delete User A's task | Deletion rejected |
| IT-08 | Perform protected operation without a token | Access rejected |
| IT-09 | Perform protected operation using an expired token | Access rejected |
| IT-10 | Perform protected operation using a tampered token | Access rejected |
| IT-11 | Create a task, calculate priority and retrieve it | Saved values remain correct |
| IT-12 | Create prerequisite and dependent tasks | Completion rules enforced |
| IT-13 | Generate schedule using user availability | Capacity and task constraints respected |

# 7. Requirements-to-Test Traceability

This section connects the functional requirements defined in the SRS with their corresponding tests.

| Requirement | Description | Related Tests |
|---|---|---|
| FR-01 | Course and task management | IT-03, IT-04 |
| FR-02 | Priority calculation | UT-PRI-01 to UT-PRI-06 |
| FR-03 | Workload analysis | UT-WORK-01 to UT-WORK-05 |
| FR-04 | Conflict detection | Conflict unit tests |
| FR-05 | Schedule generation | UT-SCH-01 to UT-SCH-06 |
| FR-06 | Task dependencies | UT-DEP-01 to UT-DEP-04 |
| FR-07 | Academic analytics | UT-ANA-01 to UT-ANA-05 |
| FR-08 | Registration and login | UT-AUTH-01 to UT-AUTH-06 |
| FR-09 | JWT validation | UT-TOKEN-01 to UT-TOKEN-05 |
| FR-10 | Protected application workflows | IT-02, IT-08 |
| FR-11 | Logout and token handling | Logout and token-expiry tests |

# 8. Test Execution and Results

The automated unit and integration test suite is included in `tests/`. Tests use a temporary SQLite database created by the pytest fixtures, separate from the local demonstration database. Run `python -m pytest -v` from the project root after installing `requirements.txt`. The GitHub Actions workflow runs the same command on pushes and pull requests.

**Execution status:** Do not record pass/fail totals until the command has completed successfully in the submission environment. Attach a screenshot or link to the successful GitHub Actions run as CI evidence.

| Test Category | Test file(s) | Execution record |
|---|---|---|
| Authentication and token validation | `test_auth.py`, `test_authorization.py` | Run with pytest; record CI result |
| Authorization and ownership | `test_authorization.py`, `test_integration.py` | Run with pytest; record CI result |
| Priority | `test_priority.py` | Run with pytest; record CI result |
| Workload and conflicts | `test_workload.py`, `test_conflicts.py` | Run with pytest; record CI result |
| Dependencies | `test_dependencies.py`, `test_integration.py` | Run with pytest; record CI result |
| Scheduling | `test_schedule.py` | Run with pytest; record CI result |
| Analytics | `test_analytics.py` | Run with pytest; record CI result |
| Courses and tasks | `test_courses.py`, `test_tasks.py` | Run with pytest; record CI result |

Test results will be updated using actual Pytest output. No test will be marked as passed before successful execution.

# 9. Defect Reporting

If a test fails, the issue will be documented with:

- Defect ID.
- Related test ID.
- Description of the issue.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Resolution status.

# 10. Test Completion Criteria

Testing will be considered complete when:

1. All planned unit tests have been executed.
2. All planned integration tests have been executed.
3. Authentication and token validation work correctly.
4. Unauthorized access is rejected.
5. User data isolation is verified.
6. Workload and priority calculations return correct results.
7. Scheduling respects capacity and dependency rules.
8. Critical defects are resolved.
9. GitHub Actions successfully executes the automated tests.

# 11. Conclusion

This Software Test Specification defines a structured approach for verifying the Smart Academic Workload Planner.

Unit testing will verify individual services, while integration testing will verify complete workflows.

Security testing will verify authentication, authorization and user data isolation.

The automated test suite and GitHub Actions CI workflow will provide repeatable verification of the application's correctness and reliability.

---

**End of Software Test Specification (STS)**