
# Smart Academic Workload Planner

A Python and Streamlit-based application designed to help students manage their academic workload, organize tasks, track deadlines, and generate study schedules.

## Features

- User Registration and Login
- Course Management
- Task Management
- Task Priority Calculation
- Workload Analysis
- Weekly Availability Management
- Deadline Conflict Detection
- Task Dependencies
- Study Schedule Generation
- Progress Analytics
- SQLite Database
- Automated Testing with Pytest
- GitHub Actions CI Workflow

## Technology Stack

- Python
- Streamlit
- SQLite
- Pytest
- GitHub Actions
- JWT Authentication

## Project Structure

The complete application source code is available inside the `workload_planner/` directory.

## Installation and Setup

1. Clone the repository:

   `git clone https://github.com/DevwithSanjay/Smart-Academic-Workload-Planner.git`

2. Open the project directory:

   `cd Smart-Academic-Workload-Planner/workload_planner`

3. Install dependencies:

   `pip install -r requirements.txt`

4. Run the application:

   `streamlit run app.py`

## Run Automated Tests

From the `workload_planner` directory, execute:

`pytest -v`

## Continuous Integration

GitHub Actions automatically runs the automated test suite on pushes and pull requests to the main branch.

## Documentation

Project documentation, including SRS, SDS, STS, and diagrams, is available inside `workload_planner/docs/`.

## Database

The application uses a local SQLite database. Database setup and sample data scripts are available inside `workload_planner/database/`.
