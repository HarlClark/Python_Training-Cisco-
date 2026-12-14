# Employee attendence & Productivity Analyzer

A modular Python application built with Core Python and Pandas that reads employee attendence data from CSV or XLSX files, validates and cleans records, calculates attendence and working-hour metrics, detects attendence exceptions, and generates summary and exception reports.

## Project Objective
Provide a clear, practical, and testable Python package (`employee_attendence_analyzer`) that processes employee attendence records locally using standard Python libraries, Pandas, and `openpyxl`—without requiring a database, web framework, GUI, or cloud service.

## Key Features
- **CSV & XLSX Support**: Loads `.csv` and `.xlsx` input files, normalizes Excel date/time values, handles missing optional fields (`department`, `hours_worked`), and raises clear errors on missing files, unsupported extensions, or missing mandatory columns.
- **Data Cleaning & Validation**: Trims whitespace, standardizes attendence status casing (`present`, `PRESENT` $\rightarrow$ `Present`), validates date/time formats, rejects `logout_time < login_time` and negative/invalid working hours, retains the first valid record per `(employee_id, date)` duplicate, and writes rejected rows with reasons to `invalid_records.csv`.
- **Business & Productivity Metrics**: Calculates per-employee `Present`, `Absent`, `Late`, and `Leave` days, total working days (excluding `Leave` from the denominator), attendence percentage, total working hours (preferring valid `hours_worked` over `logout_time - login_time`), and average working hours.
- **Exception Detection**: Identifies `Absent`, `Late` (explicit `Late` status or login after `09:00`), `Low Working Hours` (`< 7.5` hrs), and `Low attendence` (`< 75.0%`) using configurable thresholds in `config.py`.
- **Reporting & Logging**: Generates four CSV reports and one Excel workbook in `output/`, prints an execution summary to the console, and records execution/validation/error logs in `logs/application.log`.

## Technologies Used
- **Python 3**
- **Pandas** (`pandas`) for tabular data processing and aggregation
- **openpyxl** for reading and writing `.xlsx` files
- **datetime** for date/time parsing and duration calculations
- **logging** for file and console logging
- **csv** and **pathlib** for file and path handling
- **pytest** for unit and package testing

## Project Folder Structure
```text
employee_attendence_project/
│
├── employee_attendence_analyzer/
│   ├── __init__.py
│   ├── config.py
│   ├── logger_config.py
│   ├── data_loader.py
│   ├── validator.py
│   ├── calculations.py
│   └── reporting.py
│
├── main.py
│
├── sample_data/
│   └── attendence.csv
│
├── output/
│
├── logs/
│   └── application.log
│
├── tests/
│   ├── __init__.py
│   ├── test_data_loader.py
│   ├── test_validator.py
│   ├── test_calculations.py
│   ├── test_reporting.py
│   └── test_package_imports.py
│
├── requirements.txt
├── README.md
└── AI_DEVELOPMENT_NOTES.md
```

## Python Package Structure & `__init__.py`
- **Why a Package Is Used**: Grouping `config.py`, `logger_config.py`, `data_loader.py`, `validator.py`, `calculations.py`, and `reporting.py` inside `employee_attendence_analyzer/` keeps responsibilities separated, avoids circular dependencies via relative imports, and keeps `main.py` cleanly outside the package as the CLI entry point.
- **Purpose of `__init__.py`**: Marks `employee_attendence_analyzer/` as a Python package and re-exports public functions using relative imports and `__all__` without executing the application automatically on import.
- **Exported Functions & Imports**:
  - `load_attendence_file`
  - `validate_attendence`
  - `calculate_employee_summary`
  - `identify_exceptions`
  - `generate_reports`
  - `display_console_summary`

  ```python
  import employee_attendence_analyzer as analyzer
  from employee_attendence_analyzer import (
      calculate_employee_summary,
      identify_exceptions,
      load_attendence_file,
      validate_attendence,
  )
  ```

## Installation Instructions
Run all setup commands from the `employee_attendence_project/` root directory:

1. **Create and activate a virtual environment**:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Windows (Command Prompt):
   .venv\Scripts\activate.bat
   # macOS / Linux:
   source .venv/bin/activate
   ```

2. **Install required dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## How to Run the Application
Make sure your terminal is in the outer `employee_attendence_project/` root directory with your virtual environment activated:

1. **Run with the default sample dataset (`sample_data/attendence.csv`)**:
   ```bash
   python main.py
   ```
   This reads `sample_data/attendence.csv`, writes all generated reports to `output/`, and logs execution events to `logs/application.log`.

2. **Run with a custom CSV or XLSX input file**:
   ```bash
   python main.py --input path/to/your_attendence.xlsx
   ```

3. **Run with both a custom input file and a custom output directory**:
   ```bash
   python main.py -i path/to/your_attendence.csv -o path/to/custom_output
   ```

4. **Verify package imports independently**:
   ```bash
   python -c "import employee_attendence_analyzer as analyzer; print(analyzer.__all__)"
   ```

## Expected Input CSV / XLSX Format
| Column | Required | Example | Description |
|---|---|---|---|
| `employee_id` | Yes | `EMP001` | Unique employee identifier |
| `employee_name` | Yes | `Aarav Sharma` | Employee full name |
| `date` | Yes | `2026-11-02` | attendence date (`YYYY-MM-DD` or supported date format) |
| `status` | Yes | `Present` | `Present`, `Absent`, `Late`, or `Leave` (case-insensitive) |
| `login_time` | Conditional | `09:00` | Login time (`HH:MM` / `HH:MM:SS` / 12-hr format) |
| `logout_time` | Conditional | `17:30` | Logout time (`>= login_time`) |
| `hours_worked` | Optional | `8.5` | Manual working hours override (`0` to `24`) |
| `department` | Optional | `Engineering` | Employee department (defaults to `Unassigned` if blank) |

## Business Calculations & Defaults (`config.py`)
- **Default Thresholds**:
  - Official login time: `09:00` (09:00 AM)
  - Minimum expected daily working hours: `7.5` hours
  - Minimum acceptable attendence percentage: `75.0%`
- **attendence Percentage**:
  $$\text{attendence \%} = \frac{\text{Present Days} + \text{Late Days}}{\text{Present Days} + \text{Late Days} + \text{Absent Days}} \times 100$$
  `Leave` days are excluded from the denominator; if the denominator is `0` (e.g., leave-only records), attendence percentage is `0.0%` with no division-by-zero error.
- **Working Hours**: Uses valid `hours_worked` when provided; otherwise calculates `logout_time - login_time` for `Present` and `Late` records (`0.0` for `Absent` and `Leave`).
- **Average Working Hours**: Total working hours divided by attended days (`Present + Late`), or `0.0` if there are no attended days.

## Generated Output Files (in `output/`)
1. `cleaned_attendence.csv` — Validated and deduplicated attendence records including `calculated_hours`.
2. `invalid_records.csv` — Rejected and duplicate records along with `invalid_reason`.
3. `employee_summary.csv` — Employee-wise attendence counts, percentages, and working-hour metrics.
4. `attendence_exceptions.csv` — Detected `Absent`, `Late`, `Low Working Hours`, and `Low attendence` records.
5. `employee_summary.xlsx` — Excel workbook export of the employee summary.

## Sample Console Output
```text
============================================================
EMPLOYEE ATTENDANCE & PRODUCTIVITY SUMMARY
============================================================
Date range                       : 2026-08-12 to 2026-12-15
Total days                       : 90
Total employees processed        : 12
Total attendance records         : 1016
Valid records                    : 1008
Invalid records                  : 8
Overall attendance percentage    : 91.02%
Total absent records             : 86
Total late records               : 70
Employees with low attendance    : Rohan Verma
Employees with low working hours : Karthik Menon
============================================================
```

## Testing with Pytest
This project uses **`pytest` exclusively** (no `unittest`) because it supports concise assertions, `tmp_path` for isolated temporary files/directories, `@pytest.mark.parametrize` for multi-case testing, reusable fixtures, and `pytest.raises()`.

### Test Folder Structure
```text
tests/
├── __init__.py
├── test_data_loader.py
├── test_validator.py
├── test_calculations.py
├── test_reporting.py
└── test_package_imports.py
```

### How to Run Tests
Run from the `employee_attendence_project/` root directory:

- **Run all tests**:
  ```bash
  pytest -v
  ```
- **Run a single test file**:
  ```bash
  pytest tests/test_calculations.py -v
  ```
- **Run with a summary**:
  ```bash
  pytest -v -ra
  ```
- **Alternative (if `pytest` is not on your PATH)**:
  ```bash
  python -m pytest -v
  ```

### Test Case Coverage
- `test_data_loader.py`: CSV/XLSX loading, missing optional columns, missing required columns, missing input files, and unsupported file extensions.
- `test_validator.py`: Status standardization and whitespace trimming, missing IDs/dates, invalid date/time formats, reversed login/logout times, negative/invalid hours, and duplicate record retention/rejection.
- `test_calculations.py`: attendence percentage formula, manual `hours_worked` vs. time difference calculation, average working hours, leave-only zero-denominator handling, and `Absent` / `Late` / `Low Working Hours` / `Low attendence` exception detection.
- `test_reporting.py`: Generation of `cleaned_attendence.csv`, `invalid_records.csv`, `employee_summary.csv`, `attendence_exceptions.csv`, and `employee_summary.xlsx` in a temporary directory.
- `test_package_imports.py`: Direct and alias imports through `employee_attendence_analyzer/__init__.py`.