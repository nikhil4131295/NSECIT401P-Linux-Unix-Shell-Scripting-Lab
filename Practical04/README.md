# Practical 04: Manipulate and Extract Text Data Using `sed` and `awk`

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module II – Text Processing & Data Manipulation Mastery
- **Mapped CO:** CO2, CO3
- **Difficulty:** Intermediate
- **Environment:** Ubuntu Linux (via OrbStack), Bash shell

## Aim
To perform search, substitution, deletion, field processing, pattern scanning, and report generation using `sed` and `awk`.

## Core Concept
- **`sed` (Stream Editor):** Processes text line by line for filtering (`/pattern/p`), deleting (`/pattern/d`), and substituting (`s/old/new/g`) text in output without altering the original file unless `-i` is used.
- **`awk`:** A pattern-scanning and field-processing tool suited for structured files (like CSVs), conditions, arithmetic, counters, and formatted reports using built-in variables such as `NR` (line/record number) and positional fields (`$1`, `$2`, ...).
- **Note on PDF Correction:** Rows in `marks.csv` include a space after each comma (e.g., `1, Asha, IT, 82`). Using `-F', *'` instead of `-F','` trims those leading spaces so `$3=="IT"` matches properly and output stays cleanly formatted.

## Procedure
1. Pull the latest repository changes, create `~/NSECIT401P/Practical04`, and switch into it.
2. Create the sample files `server.log` (5 log entries) and `marks.csv` (header + 5 student rows).
3. Use `sed` to print only `ERROR` lines, replace `INFO` with `INFORMATION` in displayed output, and hide `WARNING` lines.
4. Use `awk` with `-F', *'` to print student names and marks while skipping the header (`NR>1`).
5. Filter `IT` department records and compute the average marks across all students using `awk`.
6. Count total `ERROR` entries inside `server.log` using `awk`.
7. Save a titled IT department marks report to `it_report.txt` and inspect it with `cat`.
8. Display `server.log` and `marks.csv` again to confirm neither source file was modified.

## Commands Executed
```bash
cd ~/NSECIT401P
git pull
mkdir -p Practical04
cd Practical04
cat > server.log <<'EOF'
2026-12-01 INFO Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFO Backup completed
2026-12-02 WARNING High memory usage
2026-12-03 ERROR Application failed to start
EOF
cat > marks.csv <<'EOF'
Roll, Name, Department, Marks
1, Asha, IT, 82
2, Rohan, HR, 68
3, Meera, IT, 91
4, Arjun, Sales, 74
5, Neha, IT, 56
EOF
sed -n '/ERROR/p' server.log
sed 's/INFO/INFORMATION/g' server.log
sed '/WARNING/d' server.log
awk -F', *' 'NR>1 {print $2, $4}' marks.csv
awk -F', *' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
awk -F', *' 'NR>1 {sum+=$4; count++} END {if (count > 0) print "Average marks:", sum/count}' marks.csv
awk '/ERROR/ {count++} END {print "Error count:", count}' server.log
{
  echo "IT Department Marks Report"
  awk -F', *' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
} > it_report.txt
cat it_report.txt
cat server.log
cat marks.csv
```

## Command-Wise Breakdown & Observation

| S. No. | Command | What It Did in This Practical (Observation) |
| :--- | :--- | :--- |
| 1 | `cd ~/NSECIT401P` | Moved to the root Linux lab repository directory. |
| 2 | `git pull` | Synced local `main` with GitHub before starting so no remote edits conflict later. |
| 3 | `mkdir -p Practical04` | Created the isolated `Practical04` directory safely without error if present. |
| 4 | `cd Practical04` | Switched into `Practical04` so all sample data and reports stay contained. |
| 5 | `cat > server.log <<'EOF' ... EOF` | Created `server.log` with 5 timestamped entries (2 `INFO`, 2 `ERROR`, 1 `WARNING`). |
| 6 | `cat > marks.csv <<'EOF' ... EOF` | Created `marks.csv` with a header line and 5 student records across `IT`, `HR`, and `Sales`. |
| 7 | `sed -n '/ERROR/p' server.log` | Suppressed default line printing (`-n`) and printed only the 2 lines matching `ERROR`. |
| 8 | `sed 's/INFO/INFORMATION/g' server.log` | Substituted `INFO` with `INFORMATION` in displayed output across both `INFO` entries without altering `server.log`. |
| 9 | `sed '/WARNING/d' server.log` | Excluded the `WARNING` entry from displayed output, printing the remaining 4 lines. |
| 10 | `awk -F', *' 'NR>1 {print $2, $4}' marks.csv` | Skipped the header (`NR>1`) and printed name and marks for all 5 students without leading spaces. |
| 11 | `awk -F', *' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv` | Filtered `IT` department rows and printed `Asha 82`, `Meera 91`, and `Neha 56`. |
| 12 | `awk -F', *' 'NR>1 {sum+=$4; count++} END {if (count > 0) print "Average marks:", sum/count}' marks.csv` | Summed the 5 marks (`371 / 5`) and printed `Average marks: 74.2`. |
| 13 | `awk '/ERROR/ {count++} END {print "Error count:", count}' server.log` | Scanned `server.log` for `ERROR` lines and printed `Error count: 2`. |
| 14 | `{ echo "IT Department Marks Report"; awk -F', *' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv; } > it_report.txt` | Grouped a report header and filtered `awk` output into a single file named `it_report.txt`. |
| 15 | `cat it_report.txt` | Displayed the generated report header followed by the 3 `IT` student entries. |
| 16 | `cat server.log` | Confirmed original `INFO` and `WARNING` entries stayed intact (Step 49 verification). |
| 17 | `cat marks.csv` | Confirmed the header and all 5 student rows remained unmodified (Step 49 verification). |

## Source Data Integrity Check (Step 49)
Because neither `sed -i` nor in-place redirection onto the input files was used, both `server.log` (all 5 original entries, unchanged `INFO` and `WARNING` lines) and `marks.csv` (header + all 5 student records) remained completely unmodified after generating `it_report.txt`.

## Output Screenshots

<img width="2875" height="1673" alt="SCR-20261225-ncej" src="https://github.com/user-attachments/assets/b632e935-d96f-47d3-bb94-ad886834a1d0" />
<img width="1440" height="681" alt="SCR-20261225-nchw" src="https://github.com/user-attachments/assets/4a142268-bd80-4af9-a195-e4c9a92c3d19" />

## Conclusion
Successfully filtered, substituted, and excluded log lines using `sed`, extracted CSV columns, computed the average marks (`74.2`) and error count (`2`) using `awk`, generated `it_report.txt`, and confirmed both source files stayed intact.

**CO Mapping Justification (CO2, CO3):** CO2 is addressed by applying text-processing and data-extraction utilities (`sed` and `awk`). CO3 is addressed by analysing log and CSV patterns and combining processing logic to produce a structured report.

## Post-Lab Questions

### Q1. What is the difference between `sed` and `awk`?
**`sed`** is a lightweight stream editor designed primarily for line-based search, deletion, insertion, and text substitution (`s/old/new/g`). **`awk`** is a full pattern-scanning and data-processing language built for structured fields/columns, conditionals, variables, arithmetic calculations, and formatted reports.

### Q2. What does `-F','` specify in `awk`?
`-F','` sets the input field separator (`FS`) to a comma (`,`) instead of the default whitespace, allowing `awk` to split CSV lines into fields (`$1`, `$2`, `$3`, etc.). *(When fields include spaces after commas, `-F', *'` strips the trailing spaces too.)*

### Q3. What is the purpose of `NR` in `awk`?
`NR` (*Number of Records*) stores the current line number being processed. In this practical, `NR>1` skips the CSV header line (`Roll, Name, Department, Marks`) so only student rows are printed or averaged.

### Q4. How does `sed -n` differ from `sed` without `-n`?
Without `-n`, `sed` automatically prints **every** input line after applying its editing command. With `-n`, automatic printing is suppressed so only lines explicitly printed with the `p` command (e.g., `sed -n '/ERROR/p' server.log`) appear in the output.

### Q5. Write an `awk` expression to display records where marks are greater than 75.
```bash
awk -F', *' 'NR>1 && $4 > 75' marks.csv
```
This skips the header row and prints the records for **Asha** (`82`) and **Meera** (`91`).
