# Practical 03: Process Text Files Using `grep`, `cut`, `sort`, `uniq`, `wc`, Pipes and Redirection

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module II
- **Mapped CO:** CO2
- **Environment:** Ubuntu Linux (via OrbStack), Bash shell

## Aim
To filter, extract, sort, deduplicate, and count text data from a structured file using `grep`, `cut`, `sort`, `uniq`, and `wc`, and to chain commands together using pipes (`|`) and output redirection (`>`).

## Core Concept
- **Text Filters:** `grep` selects matching lines, `cut` extracts columns by delimiter, `sort` orders lines, `uniq` collapses or counts adjacent duplicates, and `wc` counts lines, words, and bytes.
- **Pipe (`|`):** Sends the standard output of one command directly into the standard input of the next without creating intermediate files.
- **Output Redirection (`>`):** Writes command output to a file (creating or overwriting it) instead of printing it to the terminal.
- **Note on PDF Corrections:** `wc -1` was corrected to `wc -l` (letter `l`), and `grep ',IT,'` was corrected to `grep ', IT,'` to match the space after each comma in `employees.txt`.

## Procedure
1. Create and enter `~/NSECIT401P/Practical03`, then populate the sample CSV-style dataset `employees.txt`.
2. Use `grep` to filter records belonging to the `IT` department.
3. Use `cut` with a comma delimiter (`-d','`) to extract employee names and department fields.
4. Sort the records alphabetically by employee name using `sort -t',' -k2`.
5. Combine `cut`, `sort`, and `uniq` (with and without `-c`) to list unique departments and their frequencies.
6. Count total lines, words, and bytes in `employees.txt` with `wc -l`, `wc -w`, and `wc -c`.
7. Chain `grep` and `cut` with a pipe (`|`) and redirect (`>`) the filtered IT names into `it_employees.txt`.
8. Run `grep` and `cut` separately via temporary files and verify with `diff -s` that both approaches produce identical output, then remove the temporary files.

## Commands Executed
```bash
cd ~/NSECIT401P
mkdir -p Practical03
cd Practical03
cat > employees.txt <<'EOF'
E101, Asha, IT, 45000
E102, Rohan, HR, 38000
E103, Meera, IT, 52000
E104, Arjun, Sales, 41000
E105, Neha, IT, 48000
E106, Kabir, HR, 39000
E107, Meera, IT, 52000
EOF
grep ', IT,' employees.txt
cut -d',' -f2 employees.txt
cut -d',' -f2,3 employees.txt
sort -t',' -k2 employees.txt
cut -d',' -f3 employees.txt | sort | uniq
cut -d',' -f3 employees.txt | sort | uniq -c
wc -l employees.txt
wc -w employees.txt
wc -c employees.txt
grep ', IT,' employees.txt | cut -d',' -f2 > it_employees.txt
cat it_employees.txt
grep ', IT,' employees.txt > temp_it.txt
cut -d',' -f2 temp_it.txt > temp_it_names.txt
cat temp_it_names.txt
diff -s temp_it_names.txt it_employees.txt
rm temp_it.txt temp_it_names.txt
```

## Command-Wise Breakdown & Observation

| S. No. | Command | What It Did in This Practical (Observation) |
| :--- | :--- | :--- |
| 1 | `cd ~/NSECIT401P` | Moved into the main Linux lab repository folder. |
| 2 | `mkdir -p Practical03` | Created the dedicated `Practical03` folder without error if it already existed. |
| 3 | `cd Practical03` | Switched into `Practical03` so all datasets and output files stay isolated. |
| 4 | `cat > employees.txt <<'EOF' ... EOF` | Created `employees.txt` with 7 comma-and-space-separated employee records (ID, name, department, salary). |
| 5 | `grep ', IT,' employees.txt` | Filtered and printed only the 4 full rows belonging to the `IT` department (`E101`, `E103`, `E105`, `E107`). |
| 6 | `cut -d',' -f2 employees.txt` | Extracted field 2 (all 7 employee names, each with a leading space from after the comma). |
| 7 | `cut -d',' -f2,3 employees.txt` | Extracted both field 2 and field 3 (name and department) for all 7 employees. |
| 8 | `sort -t',' -k2 employees.txt` | Sorted all 7 rows alphabetically by employee name (`Arjun` through `Rohan`), keeping `E103` before `E107` for duplicate name `Meera`. |
| 9 | `cut -d',' -f3 employees.txt \| sort \| uniq` | Extracted departments, grouped identical names together with `sort`, and printed the 3 unique departments (`HR`, `IT`, `Sales`). |
| 10 | `cut -d',' -f3 employees.txt \| sort \| uniq -c` | Counted occurrences of each sorted department: `2 HR`, `4 IT`, and `1 Sales`. |
| 11 | `wc -l employees.txt` | Counted total lines in `employees.txt` and returned `7`. |
| 12 | `wc -w employees.txt` | Counted total whitespace-separated words in `employees.txt` and returned `28` (4 fields per row across 7 rows). |
| 13 | `wc -c employees.txt` | Counted total bytes/characters in `employees.txt` (including spaces, commas, and newlines) and returned `162`. |
| 14 | `grep ', IT,' employees.txt \| cut -d',' -f2 > it_employees.txt` | Chained `grep` into `cut` via a pipe to extract only IT employee names and saved the result to `it_employees.txt`. |
| 15 | `cat it_employees.txt` | Displayed the 4 IT names saved by the pipeline: `Asha`, `Meera`, `Neha`, and `Meera`. |
| 16 | `grep ', IT,' employees.txt > temp_it.txt` | Ran the filtering step on its own and stored the 4 full IT rows in a temporary file for Step 36 comparison. |
| 17 | `cut -d',' -f2 temp_it.txt > temp_it_names.txt` | Ran the column-extraction step separately on `temp_it.txt` and saved the names to `temp_it_names.txt`. |
| 18 | `cat temp_it_names.txt` | Visually verified that the two-step output matched `it_employees.txt` line for line. |
| 19 | `diff -s temp_it_names.txt it_employees.txt` | Compared both files byte-for-byte and reported `Files temp_it_names.txt and it_employees.txt are identical`. |
| 20 | `rm temp_it.txt temp_it_names.txt` | Deleted both temporary comparison files, leaving only `employees.txt` and `it_employees.txt`. |

## Individual Commands vs. Combined Pipeline (Step 36 Comparison)

| Approach | Command Pattern | Output Produced |
| :--- | :--- | :--- |
| `grep` alone | `grep ', IT,' employees.txt` | 4 rows (IT only), but all 4 columns remain. |
| `cut` alone | `cut -d',' -f2 employees.txt` | Name column only, but all 7 employees (including HR and Sales). |
| Combined pipeline | `grep ', IT,' employees.txt \| cut -d',' -f2` | Only the 4 IT employee names in one pass, matching the separate two-file run verified by `diff -s` without modifying `employees.txt`. |

## Conclusion
Successfully processed `employees.txt` using `grep`, `cut`, `sort`, `uniq`, and `wc`, saved the piped output to `it_employees.txt`, and confirmed with `diff -s` that chaining commands with `|` produces the exact same result as running them separately with intermediate files.

**CO Mapping Justification (CO2):** Addressed by applying standard Linux text-processing filters, pipes, and output redirection to extract, summarize, and verify structured data from a file.

## Post-Lab Questions

### Q37. What is the purpose of a pipe (`|`)?
A pipe (`|`) connects the standard output of one command directly to the standard input of the next command. It lets you chain multiple utilities into a single workflow without creating intermediate temporary files (for example, `grep ', IT,' employees.txt | cut -d',' -f2`).

### Q38. Differentiate between `>` and `>>` redirection.
- **`>`** redirects command output to a file by creating it if it does not exist, or **overwriting** its existing contents if it already does (e.g., `> it_employees.txt`).
- **`>>`** redirects command output by **appending** it to the end of the file while preserving all previous contents.

### Q39. Why is `sort` commonly used before `uniq`?
`uniq` only detects and collapses **adjacent** duplicate lines. Running `sort` first (e.g., `cut -d',' -f3 employees.txt | sort | uniq -c`) groups identical lines next to each other so `uniq` can accurately filter or count every duplicate in the file.

### Q40. What is the purpose of the `-d` option in `cut`?
`-d` sets the **field delimiter** character used to split each line into columns instead of the default tab character. In this practical, `cut -d',' -f2` uses the comma (`,`) delimiter to extract the employee name column.

### Q41. How can `grep` be used for case-insensitive searching?
Pass the **`-i`** flag to `grep` (e.g., `grep -i ', it,' employees.txt`). This ignores letter casing so `IT`, `it`, `It`, and `iT` all match.

## Post-Lab Questions

### Q37. What is the purpose of a pipe (`|`)?
A pipe (`|`) connects the standard output of one command directly to the standard input of the next command. It lets you chain multiple utilities into a single workflow without creating intermediate temporary files (for example, `grep ', IT,' employees.txt | cut -d',' -f2`).

### Q38. Differentiate between `>` and `>>` redirection.
- **`>`** redirects command output to a file by creating it if it does not exist, or **overwriting** its existing contents if it already does (e.g., `> it_employees.txt`).
- **`>>`** redirects command output by **appending** it to the end of the file while preserving all previous contents.

### Q39. Why is `sort` commonly used before `uniq`?
`uniq` only detects and collapses **adjacent** duplicate lines. Running `sort` first (e.g., `cut -d',' -f3 employees.txt | sort | uniq -c`) groups identical lines next to each other so `uniq` can accurately filter or count every duplicate in the file.

### Q40. What is the purpose of the `-d` option in `cut`?
`-d` sets the **field delimiter** character used to split each line into columns instead of the default tab character. In this practical, `cut -d',' -f2` uses the comma (`,`) delimiter to extract the employee name column.

### Q41. How can `grep` be used for case-insensitive searching?
Pass the **`-i`** flag to `grep` (e.g., `grep -i ', it,' employees.txt`). This ignores letter casing so `IT`, `it`, `It`, and `iT` all match.
