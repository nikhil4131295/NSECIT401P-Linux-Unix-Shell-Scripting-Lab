# Practical 02: Manage Files, Permissions, Processes and Basic User Information

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module I – Linux Ecosystem & Command Line Proficiency
- **Mapped CO:** CO1, CO2
- **Difficulty:** Basic-Intermediate
- **Environment:** Ubuntu Linux (via OrbStack), Bash shell

## Aim
To perform file and directory administration, inspect and modify file permissions, monitor processes, and examine user information in Linux.

## Prerequisites & Requirements
- Completion of Practical 1 and familiarity with `pwd`, `ls`, `mkdir`, `touch`, and the terminal.
- **Software / Tools:** Ubuntu Linux (Bash shell); optional Docker environment if installed and permitted by faculty.

## Theory / Concept
- **File Permissions:** Linux controls access for **Owner (`u`)**, **Group (`g`)**, and **Others (`o`)** using **read (`r` = 4)**, **write (`w` = 2)**, and **execute (`x` = 1)**.
- **Numeric `chmod 640`:** Assigns `6` (read/write) to owner, `4` (read) to group, and `0` (no access) to others, producing `-rw-r-----`.
- **Processes:** A process is a running instance of a program with a unique **Process ID (PID)**. Appending `&` runs it in the background, and `$!` captures the most recent background PID.
- **User & Group Info:** `whoami`, `id`, and `groups` inspect the active account and its group memberships.

## Procedure
1. Create the practice directory (`~/NSECIT401P/Practical02`) and switch into it.
2. Create `sample.txt` using `touch` and write text into it with `echo` redirection.
3. Inspect permissions using `ls -l`, then modify them with symbolic (`chmod u+x`) and numeric (`chmod 640`) notation.
4. Check current user and group information using `whoami`, `id`, and `groups`.
5. View running processes using `ps`, `ps -ef | head`, and `top` (press `q` to quit `top`).
6. Start a harmless background process (`sleep 300 &`), store its PID in `$PID`, verify it with `ps -p "$PID"`, stop it with `kill "$PID"`, and confirm termination.

## Commands Executed
```bash
mkdir -p ~/NSECIT401P/Practical02
cd ~/NSECIT401P/Practical02
touch sample.txt
echo "Permission practice file" > sample.txt
ls -l sample.txt
chmod u+x sample.txt
ls -l sample.txt
chmod 640 sample.txt
ls -l sample.txt
whoami
id
groups
ps
ps -ef | head
top
sleep 300 &
PID=$!
echo "Started practice process with PID: $PID"
ps -p "$PID"
kill "$PID"
ps -p "$PID"
```

## Observation (Command-Wise)

| S. No. | Command Executed | Observation |
| :--- | :--- | :--- |
| 1 | `mkdir -p ~/NSECIT401P/Practical02` | Created the dedicated `Practical02` practice directory safely. |
| 2 | `cd ~/NSECIT401P/Practical02` | Switched the working directory into `Practical02`. |
| 3 | `touch sample.txt` | Created an empty text file named `sample.txt`. |
| 4 | `echo "Permission practice file" > sample.txt` | Wrote `"Permission practice file"` into `sample.txt` using output redirection (`>`). |
| 5 | `ls -l sample.txt` | Displayed default file permissions, owner, group, size, and timestamp. |
| 6 | `chmod u+x sample.txt` | Added execute (`x`) permission for the file owner using symbolic notation. |
| 7 | `ls -l sample.txt` | Confirmed the owner permission block now included `x`. |
| 8 | `chmod 640 sample.txt` | Set owner to read/write, group to read, and others to no access. |
| 9 | `ls -l sample.txt` | Confirmed the updated permission string was `-rw-r-----`. |
| 10 | `whoami` | Displayed the currently logged-in username. |
| 11 | `id` | Displayed UID, primary GID, and supplementary groups. |
| 12 | `groups` | Listed all groups the current user belongs to. |
| 13 | `ps` | Listed active processes running in the current terminal session. |
| 14 | `ps -ef \| head` | Displayed the first 10 lines of a full-format list of all system processes. |
| 15 | `top` | Opened the live process and resource monitor (exited with `q`). |
| 16 | `sleep 300 &` | Launched a harmless 300-second sleep job in the background. |
| 17 | `PID=$!` | Stored the PID of the most recently launched background process. |
| 18 | `echo "Started practice process with PID: $PID"` \vert{} Printed the captured PID of the background `sleep` process. \vert{} \vert{} 19 \vert{} `ps -p "$PID"` | Verified the `sleep` process was actively running under that PID. |
| 20 | `kill "$PID"` \vert{} Sent a termination signal to stop only the practice `sleep` process. \vert{} \vert{} 21 \vert{} `ps -p "$PID"` | Displayed only column headers, confirming the process had stopped. |

## Environment Note
Executed in an OrbStack ARM64 Ubuntu Linux environment (Bash shell). Optional Docker inspection commands were skipped unless permitted in class.

## Output Screenshots
<img width="2880" height="1741" alt="SCR-20261218-nqaj" src="https://github.com/user-attachments/assets/af834c8f-a960-408d-b991-280203ed0585" />
<img width="2880" height="1741" alt="SCR-20261218-nqct" src="https://github.com/user-attachments/assets/d5458b98-3652-4bf7-b507-bcc6b8845255" />
<img width="2879" height="1741" alt="SCR-20261218-nqen" src="https://github.com/user-attachments/assets/b0461264-1f2e-42aa-9555-495b6bcc1d25" />


## Conclusion
Successfully inspected and modified Linux file permissions using symbolic and numeric `chmod`, checked user and group details, monitored active processes, and safely started and terminated a background process using its PID.

**CO Mapping Justification:**
- **CO1:** Addressed by understanding Linux user, process, and permission facilities.
- **CO2:** Addressed by applying command-line utilities (`chmod`, `ps`, `top`, `kill`, `id`) for basic administration.

## Post-Lab Questions

### Q24. Explain the meaning of read, write, and execute permissions.
- **Read (`r` = 4):** View file contents; list filenames in a directory.
- **Write (`w` = 2):** Modify file contents; create, rename, or delete entries inside a directory.
- **Execute (`x` = 1):** Run a file as a program/script; enter (`cd`) a directory and access items inside it.

### Q25. What is the difference between `chmod 755` and `chmod 644`?
- **`chmod 755` (`rwxr-xr-x`):** Owner has read, write, and execute; group and others have read and execute. Used for executable scripts, programs, and directories.
- **`chmod 644` (`rw-r--r--`):** Owner has read and write; group and others have read-only access. Used for regular text, config, and data files.

### Q26. What information is displayed by `ps -ef`?
Lists all running processes (`-e`) in full format (`-f`): **UID** (owner), **PID** (process ID), **PPID** (parent process ID), **C** (CPU utilization), **STIME** (start time), **TTY** (terminal), **TIME** (cumulative CPU time), and **CMD** (command and arguments).

### Q27. Why should `kill` be used carefully?
Targeting the wrong PID can stop critical system services, interrupt other jobs, or cause unsaved data loss—especially with `kill -9` (`SIGKILL`) or `sudo`. Always verify the PID with `ps` before running `kill`.

### Q28. What is a container, and how does it differ from a virtual machine?
A **container** packages an app and its dependencies while sharing the host OS kernel; a **virtual machine (VM)** emulates hardware and runs its own full guest OS and kernel. Containers start faster and use far less RAM/disk, whereas VMs provide stronger OS-level isolation.
