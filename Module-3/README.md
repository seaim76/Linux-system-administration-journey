Here is the complete, raw `README.md` for **Module 3** in a single copy-paste block:

```markdown
# Module 3: Linux Access, File System Navigation & Management

This repository documents my learning journey through **Module 3**, focusing on connecting to Linux systems remotely, understanding the Linux file system hierarchy, navigating directories, managing files, using wildcards, and working with soft and hard links.

The objective is to build foundational command-line confidence for everyday Linux administration and file workspace management.

---

## 1. Getting Started & Remote Access

Linux systems are most commonly accessed and managed through a command-line interface (CLI), either locally or remotely over SSH.

### Key Concepts
- **Case Sensitivity:** Linux commands, filenames, and paths are strictly case-sensitive.
- **Root User:** The superuser account (`/root`) with unrestricted administrative privileges.
- **Command Prompts:** Understanding standard user prompts (`$`) vs. root prompts (`#`), and recovering a prompt when a command hangs or awaits input (e.g., `Ctrl+C`).
- **Remote Access Tools:** Using **PuTTY** (Windows) or the native **SSH** command line to connect to a Linux server.

### Common Access & Account Commands
| Command | Purpose |
| :--- | :--- |
| `ssh user@hostname` | Connects to a remote Linux server via SSH. |
| `passwd` | Changes the current user's password (or another user's when run as `root`). |
| `su -` | Switches to the `root` login environment when authorized. |
| `whoami` | Displays the currently logged-in username. |

```bash
# Connect to a remote Linux host via SSH
ssh username@192.168.1.100

# Change current user password
passwd

```

---

## 2. Linux File System Structure

Linux organizes everything into a single hierarchical tree starting from the root directory (`/`).

### Key Directories

<img width="1102" height="528" alt="image" src="https://github.com/user-attachments/assets/f5319eaa-fd84-4bdd-b1bf-b8ec9feef77b" />


| Directory | Purpose |
| --- | --- |
| `/` | Root directory — the top of the entire file system hierarchy. |
| `/home` | Personal directories for regular users. |
| `/root` | Home directory for the `root` user. |
| `/etc` | System-wide configuration files. |
| `/var` | Variable data such as log files (`/var/log`). |
| `/tmp` | Temporary files created by the system and applications. |
| `/bin` & `/usr/bin` | Essential user command binaries. |

### Absolute vs. Relative Paths

* **Absolute Path:** Always starts from the root directory `/` (e.g., `/home/user/documents`).
* **Relative Path:** Starts relative to your current working directory (e.g., `documents/file.txt` or `../other_dir`).

---

## 3. File System Navigation & Properties

| Command | Purpose |
| --- | --- |
| `pwd` | Prints the current working directory. |
| `cd <path>` | Changes the current directory. |
| `ls` | Lists directory contents. |
| `ls -la` | Lists all files (including hidden files) in long format with properties. |

### Understanding `ls -l` Properties

Viewing file properties displays the **file type**, **permissions**, **link count**, **owner**, **group**, **file size**, **last modified timestamp**, and **filename**.

```bash
# Check current directory and list detailed file properties
pwd
ls -la

```

---

## 4. Creating & Copying Files and Directories

| Command | Purpose |
| --- | --- |
| `touch <file>` | Creates an empty file or updates its timestamp. |
| `mkdir <dir>` | Creates a new directory (`mkdir -p` creates parent directories). |
| `cp <src> <dest>` | Copies a file to a new location or filename. |
| `cp -r <src> <dest>` | Recursively copies a directory and all its contents. |
| `vi <file>` | Opens a file in the `vi` text editor to create or modify content. |

```bash
# Create a project directory and a file inside it
mkdir -p projects/linux-lab
touch projects/linux-lab/notes.txt

# Copy an entire directory recursively
cp -r projects/linux-lab projects/linux-lab-backup

```

---

## 5. Finding Files & Directories (`find` vs. `locate`)

| Feature | `find` | `locate` |
| --- | --- | --- |
| **How it works** | Searches the live file system in real time. | Queries a pre-built index database. |
| **Speed** | Slower on large directories. | Very fast. |
| **Accuracy** | Always up to date. | Depends on when the database was last updated (`updatedb`). |
| **Filtering** | Supports rich criteria (name, type, size, permissions, time). | Primarily matches filenames/paths. |

```bash
# Find a file by name inside /home
find /home -name "notes.txt"

# Quickly locate a file using the indexed database
locate notes.txt

```

---

## 6. Wildcards (Globbing)

Wildcards allow you to match multiple files or directories in a single command.

| Wildcard | Meaning | Example |
| --- | --- | --- |
| `*` | Matches zero or more characters. | `*.txt` matches all `.txt` files. |
| `?` | Matches any single character. | `file?.txt` matches `file1.txt`, `fileA.txt`. |
| `[]` | Matches any single character within the brackets. | `report[123].pdf` matches `report1.pdf`, `report2.pdf`, `report3.pdf`. |
| `^` / `[!...]` | Negates a character set (excludes specified characters). | `file[!0-9].txt` excludes digits. |

---

## 7. Linux File Types & Links (`ln`)

In Linux, almost everything is treated as a file. Common file types shown by `ls -l` include:

* **`-`** : Regular file
* **`d`** : Directory
* **`l`** : Symbolic (soft) link

### Soft (Symbolic) Links vs. Hard Links

| Feature | Soft (Symbolic) Link (`ln -s`) | Hard Link (`ln`) |
| --- | --- | --- |
| **Points to** | The target file's path/name. | The underlying inode (data blocks). |
| **If original is deleted** | Link becomes broken. | Data remains accessible through the hard link. |
| **Works on directories** | Yes. | No (standard user restriction). |
| **Across filesystems** | Yes. | No. |

```bash
# Create a soft (symbolic) link
ln -s /path/to/original.txt softlink.txt

# Create a hard link
ln original.txt hardlink.txt

```

---

## 8. Practical Learning Checklist

### Completed

* [x] Welcome to Module 3
* [x] Important Things to Remember in Linux
* [x] Access to Linux System
* [x] Download and Install PuTTY
* [x] Access Linux via PuTTY or SSH command line
* [x] Command Prompts and Getting Prompts Back
* [x] What is `root`?
* [x] Changing Password

### Upcoming

* [ ] Role Play 5: Setting Up Remote Access to a Linux Server
* [ ] Introduction to Linux File System
* [ ] File System Structure and Description
* [ ] File System Navigation Commands (`cd`, `ls`, `pwd`)
* [ ] Linux File or Directory Properties
* [ ] Absolute and Relative Paths
* [ ] Role Play 6: Helping a Colleague Understand and Navigate the Linux File System
* [ ] Creating Files and Directories (`touch`, `cp`, `vi`, `mkdir`)
* [ ] Copying Directories
* [ ] Finding Files and Directories (`find`, `locate`)
* [ ] Difference Between `find` and `locate` Commands
* [ ] Wildcards (`*`, `?`, `^`, `[]`)
* [ ] Role Play 7: Helping a Coworker Manage Project Files and Use Wildcards in Linux
* [ ] Linux File Types
* [ ] Soft and Hard Links (`ln`)
* [ ] Role Play 8: Explaining File Types and Symbolic Links
* [ ] Quiz 3: Module 3 Quiz
* [ ] Module 3 Handouts
* [ ] Lab: Organize Project Files into Directories
* [ ] Lab: Organize Office Records with Wildcards and Links
* [ ] Assignment 3: Module 3 Project — Build a Linux File Workspace

---

## 9. Key Takeaways

Through this module, I am learning:

* How to securely connect to a Linux system via PuTTY and SSH.
* How the Linux file system hierarchy is structured and navigated.
* How to inspect file and directory properties and use absolute vs. relative paths.
* How to create, edit, copy, and organize files and directories from the CLI.
* How to search efficiently using `find` and `locate`.
* How to manage bulk files using wildcards.
* How Linux file types, soft links, and hard links work under the hood.

---

**Module:** 03

**Topics:** Remote Access, Linux File System, Navigation, File Management, Wildcards & Links

**Documentation:** Learning Notes, Command Reference and Practical Checklist

```

```
