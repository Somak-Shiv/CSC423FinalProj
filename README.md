# CSC423 Final Project

## Repository Structure

```
CSC423FinalProj/
├── docs/
│   ├── CSC423Proj1SomakNicko.pdf
│   └── CSC423Proj2SomakNicko.pdf
├── src/
│   └── SomakNickoProjPart3.ipynb
└── README.md
```

## Project Notebook Outline (`src/SomakNickoProjPart3.ipynb`)

The notebook implements the **SuperMaids Cleaning Company** database backend using Python and SQLite.

### 1. Setup & Configuration
- Imports `sqlite3` and `pathlib`.
- Defines database file path (`supermaids.db`).
- **Helper Function**: `get_connection()` to establish SQLite connections with foreign key constraints enabled.

### 2. Schema Creation
- **Function**: `create_schema(conn)`
- Drops existing tables (cleanup).
- Creates the following normalized tables with primary/foreign keys and constraints:
    - `Client`
    - `Employee`
    - `Equipment`
    - `Requirement`
    - `Assignment` (Junction table for Employee-Requirement)
    - `Requirement_Equipment` (Junction table for Requirement-Equipment)

### 3. Data Seeding
- **Function**: `seed_data(conn)`
- Populates all tables with initial sample data (at least 5 records per table) to demonstrate functionality.

### 4. Transaction Implementations
Implements specific business operations as Python functions:
- **Transaction 1**: `create_client_with_requirement` (Inserts into Client & Requirement)
- **Transaction 2**: `assign_employee_to_requirement` (Inserts into Assignment)
- **Transaction 3**: `add_equipment_to_requirement` (Inserts into Requirement_Equipment)
- **Transaction 4**: `update_equipment` (Updates Equipment cost/description)
- **Transaction 5**: `generate_schedule_report` (Complex JOIN query to report schedule details)

### 5. Main Execution Logic
- **Function**: `main()`
- Orchestrates the full flow:
    1. Deletes old database file for a clean state.
    2. Initializes schema and seeds data.
    3. Executes the 5 demonstration transactions.
    4. Prints a formatted "SuperMaids Schedule Report".

### 6. Comprehensive Query Testing
- Runs a suite of **13 Sample SQL Queries** to verify database integrity and answer business questions:
    1. List all clients.
    2. List employees with salaries.
    3. List equipment with costs.
    4. Show requirements with client info.
    5. Show employee assignments.
    6. Show equipment per requirement.
    7. Count requirements per client.
    8. Count assignments per employee.
    9. Calculate total equipment cost per requirement.
    10. List requirements for a specific date.
    11. List employees earning above average.
    12. Find most frequently used equipment.
    13. Show complete details for a specific requirement (complex join).
