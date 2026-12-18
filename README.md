# LinkedIn Profile Parser & Email Validator

A three-script Python workflow for collecting profiles from LinkedIn Sales Navigator, generating corporate email candidates from company format tables, and validating email deliverability.

## Project Structure

- **Main script — `parser.py` (source: `update 30.11`)** — Desktop `Tkinter` GUI application that automates LinkedIn profile scraping via `Selenium` (Firefox)[cite: 11].
  - Loads company, location, and title lists from Excel (`.xlsx`/`.xls`) or text inputs.
  - Iterates over company × location combinations, clears filters, moves titles to Keywords when results are under 20, and adds seniority filters when results exceed 1,000.
  - Runs in background threads, monitors `Too Many Requests`, CAPTCHAs, and filter-thread crashes, auto-saves to Desktop (`Saved_Data_YYYYMMDD.xlsx`), and exports Excel workbooks split by name length (`Names len 2`, `Names len more 2`, `Не указано`).
- **`generator.py` (source: `validator`)** — Email generator across all sheets of an Excel dataset and a company format workbook, using `tkinter` file dialogs[cite: 12].
  - Normalizes multi-word and single-word surname particles (`van der`, `de la`, `von`, `bin`, `al`, etc.) and supports patterns such as `Name.Surname`, `N.Surname`, `Name.S`, `NSurname`, `Name`, `Surname`, `Name_Surname`, `NameSurname`, `N_Surname`, `N_S`, `NameS`, and `Surname_N`.
- **`validator.py` (source: `validator + generator`)** — Batch email generation and verification script with hardcoded Excel paths (`btel whole (1).xlsx`, `email format.xlsx` → `updated_btel.xlsx`)[cite: 10].
  - Checks addresses via `validate_email` (MX + SMTP) and falls back to the `emails-checker.net` API when validation returns `None`.

## Requirements & Environment

- Python 3.x with standard `tkinter`[cite: 10, 11, 12]
- Packages: `pandas`, `openpyxl`, `xlsxwriter`, `selenium`, `requests`, `validate_email`[cite: 10, 11, 12]
- **Mozilla Firefox** and `driver/geckodriver.exe` next to the script (or frozen `.exe`)[cite: 11]

## Workflow

1. Run the main parser and export the scraped profiles to `.xlsx`[cite: 11].
2. Generate email candidates (and verify them if needed)[cite: 10, 12]:
   - For interactive file selection: run the generator script (`generator.py`)[cite: 12].
   - For MX/SMTP + API verification: update the Excel paths and API key in the validator script (`validator.py`)[cite: 10].

## Code & Security Notes

- `validator.py` contains a hardcoded `emails-checker.net` API key and local `C:\Users\Administrator\...` paths; move them to environment variables or a config file before publishing[cite: 10].
- In `parser.py`, auto-appending expects the `Names len 2`, `Names len more 2`, and `Не указано` sheets to already exist, and in `validator.py`, `generate_email` returns `(emails, notdefinedemails)` which the caller currently iterates over directly[cite: 10, 11].
