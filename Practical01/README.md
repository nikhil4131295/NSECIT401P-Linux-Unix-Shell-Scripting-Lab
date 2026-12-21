# Practical 01: Pre-Lab — Explore the Linux Environment and Basic Commands

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module I – Linux Ecosystem & Command Line Proficiency
- **Mapped CO:** CO1
- **Difficulty:** Basic
- **Environment:** Ubuntu Linux (via OrbStack), Bash shell

## Aim
To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

## Core Concept
- **Shell:** Reads commands typed by the user and passes them to the operating system kernel for execution.
- **Hierarchical Filesystem:** Organizes all files and directories under a single root directory (`/`).
- **Command Syntax:** Generally follows the pattern `command [options] [arguments]`.

## Procedure
1. Launch the Ubuntu Bash terminal (`orb -m ubuntu` in OrbStack, or `Ctrl+Alt+T` on Ubuntu desktop).
2. Display the current working directory using `pwd`, along with user, date, and system details.
3. List visible and hidden directory entries using `ls` and `ls -la`.
4. Navigate to the home directory (`cd ~`) and create the isolated practice directory `~/NSECIT401P/Practical01`.
5. Switch into `Practical01` and create an empty file (`introduction.txt`) using `touch`.
6. Write a short line into `introduction.txt` via output redirection (`>`) and verify it with `cat`.
7. Copy (`cp`), rename (`mv`), inspect (`ls -l`), and remove (`rm`) only the temporary duplicate file created in this exercise.
8. Return to the home directory with `cd`.

## Commands Executed
```bash
pwd
whoami
date
uname -a
ls
ls -la
cd ~
mkdir -p ~/NSECIT401P/Practical01
cd ~/NSECIT401P/Practical01
touch introduction.txt
echo "Linux shell scripting laboratory" > introduction.txt
cat introduction.txt
cp introduction.txt introduction_backup.txt
mv introduction_backup.txt copy_of_introduction.txt
ls -l
rm copy_of_introduction.txt
cd
```

## Command-Wise Breakdown & Observation

| S. No. | Command | What It Did in This Practical (Observation) |
| :--- | :--- | :--- |
| 1 | `pwd` | Printed the full absolute path of the starting directory to confirm the current location in the filesystem. |
| 2 | `whoami` | Confirmed the active logged-in Ubuntu username for the session. |
| 3 | `date` | Displayed the current system date and time. |
| 4 | `uname -a` | Showed OS, hostname, kernel release, and system architecture details (`aarch64` under OrbStack ARM64). |
| 5 | `ls` | Listed visible files and subdirectories in the current working directory. |
| 6 | `ls -la` | Revealed hidden dot-files (such as `.bashrc`) alongside regular entries in long format (permissions, owner, size, timestamp). |
| 7 | `cd ~` | Moved to the user's home directory so lab files are created in personal space rather than system or mounted paths. |
| 8 | `mkdir -p ~/NSECIT401P/Practical01` | Created both the parent `NSECIT401P` lab folder and the nested `Practical01` subfolder without error. |
| 9 | `cd ~/NSECIT401P/Practical01` | Switched into the dedicated `Practical01` directory so all file operations stay isolated. |
| 10 | `touch introduction.txt` | Created an empty (0-byte) text file named `introduction.txt` inside `Practical01`. |
| 11 | `echo "Linux shell scripting laboratory" > introduction.txt` | Wrote the line `"Linux shell scripting laboratory"` into `introduction.txt` using output redirection (`>`). |
| 12 | `cat introduction.txt` | Printed the contents of `introduction.txt` to verify the text was written properly. |
| 13 | `cp introduction.txt introduction_backup.txt` | Duplicated `introduction.txt` into a backup file (`introduction_backup.txt`), leaving the original untouched. |
| 14 | `mv introduction_backup.txt copy_of_introduction.txt` | Renamed `introduction_backup.txt` to `copy_of_introduction.txt` in the same directory. |
| 15 | `ls -l` | Verified both `introduction.txt` and `copy_of_introduction.txt` existed with identical byte sizes and metadata. |
| 16 | `rm copy_of_introduction.txt` | Permanently deleted only the temporary duplicate file, keeping `introduction.txt` intact. |
| 17 | `cd` | Returned from `Practical01` back to the home directory to close out the exercise cleanly. |

## Output Screenshot 

<img width="1440" height="900" alt="Linux-Pre-Lab-NIKHIL" src="https://github.com/user-attachments/assets/7df28bf2-9aae-4776-8934-7484e607aeb2" />

## Conclusion
Successfully navigated the Linux filesystem, inspected basic user and system information, and created, viewed, copied, renamed, and selectively deleted practice files inside an isolated workspace (`~/NSECIT401P/Practical01`).

**CO Mapping Justification (CO1):** Addressed by explaining and using the Linux shell environment and core command-line utilities to interact with a Unix-based operating system.

## Pre-Lab & Post-Lab Questions

### Q9. What is a shell? How is it different from the Linux kernel?
The **shell** (e.g., Bash) is the command-line interpreter that accepts user commands and translates them into requests. The **kernel** is the core of the OS that directly manages hardware resources (CPU, memory, storage, I/O) and executes those requests.

### Q10. What is the purpose of the `pwd` command?
`pwd` (*print working directory*) outputs the full absolute path of the directory you are currently working in.

### Q11. Differentiate between an absolute path and a relative path.
An **absolute path** starts from the root directory `/` and specifies the exact location regardless of where you are (e.g., `/home/ubuntu/NSECIT401P/Practical01`). A **relative path** is resolved from your current working directory (e.g., `Practical01/introduction.txt`).

### Q12. What is the use of the `ls -l` command?
`ls -l` displays directory contents in **long listing format**, showing file type and permissions, link count, owner, group, file size in bytes, last-modified timestamp, and filename.

### Q13. Which command displays hidden files?
`ls -a` displays hidden files and directories (entries whose names start with a dot `.`); combining it as `ls -la` adds detailed metadata.

### Q14. What is the difference between `cp` and `mv`?
`cp` creates a duplicate copy of a file or directory while keeping the source intact. `mv` moves a file to another location or renames it without leaving a duplicate behind.

### Q15. Why should students practise file deletion only inside a dedicated directory?
In Linux, `rm` deletes files permanently without moving them to a Trash/Recycle Bin. Working inside an isolated practice folder prevents accidentally erasing personal or critical system files.
