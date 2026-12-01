# LogLens

LogLens is a local, command-line Python script (`loglens.py`) that counts records in a CSV log file by log level. It is designed for undergraduate computing students and new technical interns who are comfortable using a terminal and working with basic CSV files.

For step-by-step download, setup, verification, and troubleshooting instructions, see the [Installation and Setup Guide](docs/INSTALL.md).

## What LogLens Does (and Does Not Do)

**LogLens does:**

* Count total records in a CSV log file or filter counts by log level (`INFO`, `WARN`, or `ERROR`).
* Run completely locally on your computer using only the Python standard library.

**LogLens does not:**

* Repair, rewrite, or modify your input CSV file.
* Transmit, upload, or store your log data outside your computer.
* Diagnose system failures or explain why errors occurred.

## Requirements

* **Python 3.10 or newer**
* No third-party packages or `pip install` steps are required.

> **Note:** Examples in this documentation use `python`. Depending on your system, you may need to use `python3` or `py` instead.

## Repository Structure

```text
.
├── loglens.py            # Main command-line script
├── data/
│   └── sample_logs.csv   # Verified sample CSV log file
└── docs/
    ├── INSTALL.md        # Step-by-step setup and troubleshooting guide
    └── FACT_SHEET.md     # Reference fact sheet
```

## Quick Start

From the repository root (the folder containing `loglens.py`), run LogLens against the included [sample log file](data/sample_logs.csv):

### Count records for a specific log level

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

### Count all records

Omit `--level` to count every record in the file:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### View command-line options

```bash
python loglens.py --help
```

## Command-Line Options

| Option | Required | Accepted Values | Description |
| --- | --- | --- | --- |
| `--file` | Yes | Path to a CSV file | Specifies the CSV log file to read. |
| `--level` | No | `INFO`, `WARN`, `ERROR` (uppercase) | Counts only records matching the given level. Counts all records if omitted. |
| `--help` | No | None | Displays usage syntax and available options. |

## Expected CSV Input Format

Your CSV file must include a header row with these exact column names:

* `timestamp`
* `level`
* `message`

Accepted values for the `--level` filter are uppercase `INFO`, `WARN`, and `ERROR`. See [data/sample_logs.csv](data/sample_logs.csv) for a working example:

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```

## Troubleshooting and Support

For common error messages and fixes, see the [Troubleshooting section in the Installation Guide](docs/INSTALL.md#troubleshooting).

If you open a public GitHub issue to report a problem, **do not attach private, workplace, or sensitive log files**. Instead, share:

* The exact command you ran
* The full error message
* Your Python version (`python --version`)
* A small, sanitized CSV example that reproduces the issue