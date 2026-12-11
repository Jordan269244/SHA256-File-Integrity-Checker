# SHA-256 File Integrity Checker

## Project Overview
This project uses PowerShell to calculate SHA-256 hashes for files within a specified directory and export the results into a CSV report.

## Tools Used
- PowerShell
- Visual Studio Code
- Microsoft Excel

## Functionality
- Accepts a user-provided folder path.
- Validates that the path exists and is a directory.
- Enumerates files while excluding directories.
- Calculates SHA-256 hashes.
- Records filenames, file sizes, and hashes.
- Exports results into a CSV report.

## Integrity Testing
A test file named `evidence.txt` was created and its original SHA-256 hash was recorded.

The file was then modified by adding additional text. The script was executed again, and the new hash was compared with the original.

**Result:** The SHA-256 hash changed after the file was modified, demonstrating how cryptographic hashing can help identify changes to file contents.

## Lessons Learned
This project provided practical experience with PowerShell scripting, file enumeration, conditional logic, pipeline operations, cryptographic hashing, and CSV reporting.

## Limitations
A hash comparison can identify that file contents differ, but it cannot independently establish who modified a file or when the modification occurred.
