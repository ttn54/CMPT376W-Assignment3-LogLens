# LogLens Installation and Setup Guide

This guide walks you through checking your Python environment, downloading LogLens, verifying that it works with sample data, and troubleshooting common errors. For a quick feature and command reference, see the [LogLens README](../README.md).

## Prerequisites

Before starting, make sure you have:

* **Python 3.10 or newer** (no `pip` or third-party libraries are needed; LogLens uses only the Python standard library).
* Basic familiarity with opening a terminal and running commands.
* An internet connection only to download the repository files. Once downloaded, LogLens runs completely locally and does not upload or transmit your files.

### 1. Check your Python version

Open a terminal and run:

```bash
python --version
```

If `python` is not recognized or shows a version older than 3.10, try `python3 --version` or `py --version`. Use whichever working command (`python`, `python3`, or `py`) in the steps below.

## Download and Locate the Project

### 2. Get the repository files

1. Open the LogLens repository on GitHub.
2. Select **Code** -> **Download ZIP** (or clone the repository if you use Git).
3. Extract the downloaded ZIP archive to a folder you can easily find.

No installation command (such as `pip install`) is required.

### 3. Open the repository root in your terminal

In your terminal, change into the extracted project folder that directly contains `loglens.py`:

```bash
cd path/to/your-loglens-folder
```

Verify that you are in the repository root by confirming that `loglens.py` and the `data/` folder are present in your current directory.

## Verify Your Setup

Run the following verified commands from the repository root using the included [sample log file](../data/sample_logs.csv).

### 4. Count records matching a specific level

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

### 5. Count all records

Omit the optional `--level` flag to count every record:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### 6. Check all available options

```bash
python loglens.py --help
```

## Run LogLens on Your Own CSV File

LogLens reads your CSV file without modifying it. Make sure your CSV file includes the exact column headers `timestamp`, `level`, and `message`.

From the repository root, replace `path/to/your_logs.csv` with the path to your file:

```bash
python loglens.py --file path/to/your_logs.csv --level WARN
```

Accepted `--level` values are `INFO`, `WARN`, and `ERROR` (uppercase). Omit `--level` to count all records.

## Troubleshooting

| Error or Symptom | Likely Cause | How to Fix |
| --- | --- | --- |
| `File not found: <path>` | You are not in the repository root, or the path passed to `--file` is misspelled. | Run `cd` to move into the folder containing `loglens.py`, verify the file path, and re-run the command. |
| `Cannot read file: <path>` | Your account lacks read permissions for the target file. | Check the file's read permissions or test with a readable copy of the file. |
| `CSV must contain timestamp, level, and message columns` | The CSV header row is missing one or more required columns or uses different names (such as `date` or `severity`). | Update the CSV header row so it contains exact lowercase column names: `timestamp`, `level`, and `message`. |
| `argument --level: invalid choice` | The value passed to `--level` is lowercase (e.g., `error`) or unsupported. | Use uppercase `INFO`, `WARN`, or `ERROR`. |
| `the following arguments are required: --file` | The `--file` flag was omitted before the CSV path. | Include `--file` before the path (for example, `python loglens.py --file data/sample_logs.csv`). |
| `python` command not found or syntax errors | Python 3.10+ is not installed or uses a different launcher name. | Try `python3` or `py`, and confirm your version is 3.10 or newer. |

## Reporting Issues Safely

If you encounter a problem not covered above, you can open an issue in the repository. **Never attach private, proprietary, or sensitive log files to a public issue.** Instead, include:

* A brief description of what happened and what you expected
* The exact command you ran
* The error message printed in your terminal
* Your Python version
* A minimal, sanitized CSV example (with any private information removed) that reproduces the issue