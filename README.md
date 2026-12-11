# SHA-256 File Integrity Checker

## Project Overview
A PowerShell-based digital forensics utility that calculates SHA-256 hashes for files within a specified directory and exports the results into a CSV report.

The purpose of this project is to demonstrate how cryptographic hashing can help verify file integrity and identify changes to digital evidence.

## Tools Used
- PowerShell
- Visual Studio Code
- Microsoft Excel

## Features
- Accepts a user-provided directory path.
- Validates that the specified path exists and is a directory.
- Enumerates files and excludes subdirectories.
- Calculates SHA-256 hashes for individual files.
- Records filenames, file sizes, and SHA-256 hashes.
- Exports results into a user-specified CSV report.

## How It Works
1. The user enters a directory path.
2. The script verifies that the directory exists.
3. Files within the directory are enumerated.
4. Directories are excluded from processing.
5. SHA-256 hashes are calculated for each file.
6. File information and hashes are stored in structured objects.
7. Results are exported into a CSV report.

## Integrity Testing
A test file named `evidence.txt` was created and its original SHA-256 hash was recorded.

The file was modified by adding additional text. The script was executed again, and the new hash was compared with the original.

**Result:** The SHA-256 hash changed after the file was modified, demonstrating how cryptographic hashing can help identify changes to file contents.

## Technical Skills Demonstrated
- PowerShell scripting
- Variables and conditional statements
- File and directory enumeration
- Pipeline operations
- Object creation and property selection
- SHA-256 cryptographic hashing
- CSV report generation
- Digital evidence integrity concepts

## Limitations
- The current version examines files directly inside the selected directory, not nested subdirectories.
- Hash comparisons can reveal differences in file contents but cannot independently establish who modified a file or when.
- The script is a practice utility and is not a complete forensic evidence-management system.
