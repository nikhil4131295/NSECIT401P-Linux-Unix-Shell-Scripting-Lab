# Practical 01: Explore the Linux Environment and Basic Commands

- **Module:** Module I – Linux Ecosystem & Command Line
- **Mapped CO:** CO1
- **Environment:** Ubuntu Linux (Bash shell)

## Aim
To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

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

## Sample Output
Paste your actual terminal output here (or attach a screenshot file in this folder).

## Observation
All navigation, system-information, and file-management commands executed successfully inside `~/NSECIT401P/Practical01`. Copying, renaming, listing, and selective deletion worked as expected without affecting `introduction.txt`.
