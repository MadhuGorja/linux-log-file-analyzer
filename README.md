# Linux Log File Analyzer

## Project Overview

Linux Log File Analyzer is a beginner-level Linux project designed to understand and analyze application log files using Linux command-line utilities.

In real-world environments, applications and servers continuously generate log files. Linux administrators analyze these logs to identify errors, warnings and other important events for troubleshooting.

This project simulates a basic log analysis workflow using Linux commands.

## Objectives

- Understand Linux application log files.
- Create and manage log files.
- Read and inspect log entries.
- Search for ERROR, WARNING and INFO messages.
- Count log entries and specific message types.
- Extract information using AWK.
- Filter and modify text using SED.
- Understand basic Linux text-processing techniques.

## Technologies Used

- Operating System: CentOS Stream 9
- Shell: Bash
- Editor: Vim
- Platform: Linux

## Linux Commands Practiced

| Command | Purpose |
|---|---|
| `mkdir` | Create directories |
| `touch` | Create files |
| `cd` | Change directories |
| `pwd` | Display current directory |
| `tree` | Display directory structure |
| `vim` | Edit files |
| `cat` | Display file contents |
| `head` | Display the first lines |
| `tail` | Display the last lines |
| `tail -f` | Monitor live log updates |
| `grep` | Search specific text |
| `wc` | Count lines, words and bytes |
| `awk` | Extract specific fields |
| `sed` | Filter and replace text |

## Project Structure

```text
linux-log-file-analyzer/
│
├── logs/
│   └── application.log
│
├── reports/
│   └── modified.log
│
├── screenshots/
│
└── README.md
```

## Project Implementation

### Phase 1: Project Setup
- Created the main project directory.
- Created logs and reports directories.
- Created the application log file.

### Phase 2: Create Sample Log Data
- Added sample application log entries.
- Practised INFO, WARNING and ERROR log levels.
- Used Vim to edit log files.

### Phase 3: Read and Inspect Log Files
- Used `cat` to display complete log files.
- Used `head` to display the first few entries.
- Used `tail` to display the latest entries.
- Used `tail -f` to monitor live log updates.

### Phase 4: Search Errors and Warnings
- Used `grep` to find ERROR messages.
- Searched for WARNING and INFO messages.
- Counted matching messages.
- Practised case-insensitive searching and line numbers.

### Phase 5: Count and Analyze Log Entries
- Used `wc -l` to count total log entries.
- Used `wc -w` to count words.
- Used `wc -c` to count bytes.
- Counted individual log levels.

### Phase 6: Extract Information Using AWK
- Extracted dates and timestamps.
- Displayed individual log levels.
- Filtered ERROR entries.
- Counted ERROR messages using AWK.

### Phase 7: Filter and Modify Text Using SED
- Filtered ERROR and WARNING entries.
- Practised text substitution.
- Replaced ERROR with CRITICAL in command output.
- Saved modified log output into a separate file.

## Sample Log Entries

```text
2026-12-13 09:00:00 INFO Application started
2026-12-13 09:05:00 INFO User logged in
2026-12-13 09:10:00 WARNING High memory usage
2026-12-13 09:15:00 INFO Database connected
2026-12-13 09:20:00 ERROR Database connection failed
```

## Learning Outcomes

After completing this project, I gained practical experience in:

- Linux file and directory management.
- Reading and monitoring application logs.
- Searching and filtering text using grep.
- Counting log entries using wc.
- Extracting structured information using awk.
- Modifying text using sed.
- Understanding Linux command-line pipelines and text processing.

## Future Improvements

- Identify repeated log messages using sort and uniq.
- Generate automated log analysis reports.
- Develop a Bash script to automate the analysis process.


<img width="179" height="97" alt="Screenshot 2026-12-13 214814" src="https://github.com/user-attachments/assets/a42c1104-864a-42d4-b1fc-bb59fb2c8942" />
