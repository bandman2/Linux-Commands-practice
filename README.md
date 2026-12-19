# Linux Command-Line Fundamentals and File Management

**Project type:** Academic lab  
**Focus:** Linux terminal navigation, file operations, text processing, permissions, and symbolic links

## Overview

This project documents a hands-on Linux command-line lab completed in an Ubuntu terminal. The exercises demonstrate foundational system administration skills through direct command-line practice.

## Skills Demonstrated

- Navigating the Linux filesystem with `cd` and using absolute and relative paths
- Creating files and directories with `touch` and `mkdir`
- Listing files and inspecting permissions with `ls -l`
- Writing and reading text files with shell redirection, `cat`, `head`, and `tail`
- Searching file contents with `grep`
- Copying and moving files with `cp` and `mv`
- Changing file and directory permissions with `chmod`
- Creating symbolic links with `ln -s`
- Recognizing and troubleshooting path and permission errors

## Lab Work

The screenshots in [`evidence/`](evidence/) show the terminal work completed during the lab, including:

1. Creating files and navigating between directories.
2. Verifying file creation and permissions.
3. Writing repeated text to a file and reviewing its contents.
4. Using `head`, `tail`, and `grep` to inspect and search text.
5. Creating and organizing directories and copying files.
6. Changing permissions and observing the results with `ls -l`.
7. Creating a symbolic link and verifying the link target.

## Selected Commands

```bash
pwd
cd /home/ubuntu/Documents
touch yaw.txt
mkdir Bandoh
ls -l
cat yaw.txt
head -n 3 yaw.txt
tail -n 3 yaw.txt
grep "yaw" yaw.txt
cp myfile.txt ~/Desktop
chmod 600 ~/Documents
ln -s linux01 linux011
```

These are representative commands from the exercises; paths and filenames should be adjusted to match the environment in which they are run.

## What I Learned

This lab strengthened my ability to work in a Linux terminal, understand filesystem structure, and manage files and permissions. It also provided practice interpreting common errors, such as attempting to write in a directory without the required permissions or navigating to a path that does not exist.

## Evidence

Screenshots are included in the `evidence/` folder. They are retained as lab evidence and may show the original classroom environment and filenames.

## Notes

This is a student lab project documenting command-line practice. It is not presented as production system administration experience.
