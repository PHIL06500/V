# Unix

## Overview

Unix is a family of multitasking, multiuser operating systems that originated in the late 1960s and early 1970s at AT&T Bell Labs. Its design philosophy and core concepts have had a profound and lasting influence on computing.

---

## History

- **1969**: Ken Thompson and Dennis Ritchie develop the first Unix system at Bell Labs on a PDP-7.
- **1973**: Unix is rewritten in the C programming language, making it portable across hardware.
- **1983**: BSD (Berkeley Software Distribution) variants become widely used in academia.
- **1991**: Linus Torvalds releases the Linux kernel, a Unix-like open-source operating system.
- **Today**: Unix descendants and Unix-like systems (Linux, macOS, FreeBSD) power the majority of servers, mobile devices, and supercomputers worldwide.

---

## The Unix Philosophy

Articulated by Doug McIlroy, the Unix philosophy emphasizes simplicity and composability:

1. **Write programs that do one thing and do it well.**
2. **Write programs to work together.**
3. **Write programs to handle text streams, because that is a universal interface.**

This philosophy encourages building complex behavior by combining small, focused tools rather than creating large monolithic applications.

---

## Core Concepts

### The Filesystem

Everything in Unix is represented as a file — regular files, directories, devices, and processes. The filesystem is organized as a single hierarchy rooted at `/`.

| Directory | Purpose |
|-----------|---------|
| `/`       | Root of the filesystem |
| `/bin`    | Essential user binaries |
| `/etc`    | Configuration files |
| `/home`   | User home directories |
| `/tmp`    | Temporary files |
| `/var`    | Variable data (logs, spool) |

### Processes

Every running program is a process with a unique process ID (PID). Processes can spawn child processes using `fork()`, and replace their image using `exec()`. This forms the basis of how the shell runs commands.

### Standard Streams

Unix programs communicate through three standard streams:

| Stream | File Descriptor | Default |
|--------|----------------|---------|
| `stdin`  | 0 | Keyboard |
| `stdout` | 1 | Terminal |
| `stderr` | 2 | Terminal |

Redirection (`>`, `<`, `2>`) and pipes (`|`) connect these streams between programs.

### Permissions

Every file has an owner, a group, and a set of permission bits controlling read (`r`), write (`w`), and execute (`x`) access for the owner, the group, and others.

```
-rwxr-xr--  1 alice staff  4096 Mar 14 10:00 script.sh
```

Use `chmod`, `chown`, and `chgrp` to modify permissions and ownership.

---

## Essential Commands

### Navigation

```bash
pwd          # Print working directory
ls -la       # List files with details
cd /path     # Change directory
```

### File Operations

```bash
cp src dest  # Copy file
mv src dest  # Move or rename
rm file      # Remove file
mkdir dir    # Create directory
```

### Viewing Files

```bash
cat file     # Print file contents
less file    # Page through a file
head -n 20 file  # First 20 lines
tail -f log  # Follow a log in real time
```

### Searching

```bash
grep pattern file    # Search for pattern in file
find . -name "*.txt" # Find files by name
```

### Pipes and Redirection

```bash
ls | sort | uniq          # Pipe output between commands
cat file | grep error     # Filter lines containing "error"
command > output.txt      # Redirect stdout to file
command 2>&1 | tee log    # Capture both stdout and stderr
```

### Process Management

```bash
ps aux       # List running processes
kill PID     # Terminate a process
top          # Interactive process viewer
jobs         # List background jobs
&            # Run command in background
```

---

## The Shell

The shell is a command-line interpreter that reads commands from the user or a script and executes them. Common shells include:

- **sh** — The original Bourne shell
- **bash** — Bourne Again Shell (default on most Linux systems)
- **zsh** — Z shell (default on macOS)

### Shell Scripts

Shell scripts automate sequences of commands:

```bash
#!/bin/bash
# Greet each file in a directory
for file in /tmp/*.txt; do
    echo "Found: $file"
done
```

Make a script executable and run it:

```bash
chmod +x script.sh
./script.sh
```

---

## Summary

Unix provides a stable, composable foundation for computing built on:

- A unified filesystem abstraction
- Small, focused tools that combine via pipes
- A consistent permission and process model
- A powerful scripting environment

Understanding Unix fundamentals is essential for systems programming, server administration, and software development.
