# Personal Expense Tracker

A simple command-line interface (CLI) based Personal Expense Tracker built in Python for the Evaao internship application.

## Features

- **Add Expense**: Record amount, date, note, and category.
- **View Expenses**: View all expenses with filtering options (by category, by month).
- **Update Expense**: Modify existing expense details.
- **Delete Expense**: Remove expenses from the tracker.
- **Data Persistence**: All data is saved automatically in a `expenses.json` file.
- **Summary Reports**: View total spent, spending by category, and spending by month.

## How to Run

1.  Ensure you have Python 3.x installed on your system.
2.  Download the `expense_tracker.py` file.
3.  Open your terminal/command prompt and navigate to the file's directory.
4.  Run the application using the command:
    ```bash
    python expense_tracker.py
    ```
5.  Follow the on-screen menu options to manage your expenses.

## Design & Assumptions

- **Data Storage**: Uses a simple JSON file for storage for ease of use and portability.
- **Date Format**: Uses DD-MM-YYYY format for consistency.
- **Categories**: Pre-defined categories are provided, but users can choose 'General' if none fit.
- **Error Handling**: Basic input validation is implemented to handle common errors.

## Sample Input/Output
