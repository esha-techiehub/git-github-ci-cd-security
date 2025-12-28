# Module 2: Getting Started with Git

## Overview

Module 2 introduces the fundamentals of Git, a distributed version control system widely used in software development, data analytics, DevOps, and cloud projects. This module focuses on installing Git, configuring user settings, creating repositories, and understanding Git’s internal workflow and file states. It builds the foundation required to work efficiently with Git in individual and collaborative environments.

---

## Learning Objectives

After completing this module, learners will be able to:

- Install Git on Windows, macOS, and Linux systems
- Verify Git installation successfully
- Configure Git with user identity and preferences
- Understand the difference between global and local Git configurations
- Initialize a new Git repository
- Understand the structure and purpose of the `.git` directory
- Perform an initial commit
- Explain Git’s three-stage workflow
- Identify and manage different file states in Git

---

## 1. Installing Git

Git must be installed on the system before it can be used to track and manage changes in files.

---

### 1.1 Installation on Windows

Steps to install Git on Windows:

1. Visit the official Git website: https://git-scm.com
2. Download **Git for Windows**
3. Run the downloaded installer
4. During installation, select the following recommended options:
   - Use Git from Git Bash and Command Prompt
   - Choose a default text editor (Visual Studio Code, Vim, or Notepad++)
   - Enable Git from the command line and third-party software
5. Complete the installation process

After installation, Git Bash will be available as a terminal interface for running Git commands.

---

### 1.2 Installation on macOS

Git can be installed on macOS using multiple methods.

Using Homebrew:
```bash
brew install git
```

Using Xcode Command Line Tools:
```bash
xcode-select --install
```

Manual installation:
- Download the `.dmg` installer from https://git-scm.com
- Follow the on-screen installation instructions

---

### 1.3 Installation on Linux

Git installation commands vary by Linux distribution.

Ubuntu / Debian:
```bash
sudo apt update
sudo apt install git
```

Fedora:
```bash
sudo dnf install git
```

Arch Linux:
```bash
sudo pacman -S git
```

---

### 1.4 Verifying Installation

After installation, verify Git by running the following command:

```bash
git --version
```

If Git is installed correctly, the installed version number will be displayed.

---

## 2. Initial Configuration

Before using Git, basic configuration is required to identify the user who makes commits.

---

### 2.1 The `git config` Command

The `git config` command is used to set and retrieve Git configuration values such as user identity, editor preferences, and behavior settings.

Syntax:
```bash
git config [scope] key value
```

---

### 2.2 Setting User Name and Email

Every Git commit records the author’s name and email address.

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

These details are stored in the commit history and help identify contributors.

---

### 2.3 Global vs Local Configuration

Git supports multiple configuration levels.

| Configuration Level | Scope | Description |
|--------------------|-------|-------------|
| System | Entire system | Applies to all users |
| Global | Current user | Applies to all repositories for the user |
| Local | Single repository | Applies only to a specific project |

Local configuration example:
```bash
git config user.email "project@email.com"
```

Local settings override global settings for that repository.

---

### 2.4 Configuring Default Editor

Git opens a text editor for writing commit messages.

Set Visual Studio Code as the default editor:
```bash
git config --global core.editor "code --wait"
```

---

### 2.5 Viewing Git Configuration

View all configuration settings:
```bash
git config --list
```

View a specific configuration value:
```bash
git config user.name
```

---

## 3. Creating Your First Repository

A Git repository is a directory that Git uses to track file versions and changes.

---

### 3.1 Initializing a Repository

Navigate to a project directory and run:
```bash
git init
```

This command creates a hidden `.git` directory and enables version control for the project.

---

### 3.2 Repository Structure

After initialization, the project structure typically looks like this:

```
project-folder/
│
├── .git/
├── README.md
├── app.py
└── data/
```

The `.git` directory contains all Git-related information.

---

### 3.3 Understanding the `.git` Directory

The `.git` directory is the core of the Git repository and contains:

- `HEAD` – Points to the current branch
- `config` – Repository-specific configuration
- `objects` – Stores commits and file snapshots
- `refs` – References for branches and tags
- `logs` – History of changes

The `.git` directory should never be modified manually.

---

### 3.4 Initial Commit

The initial commit records the first snapshot of the project.

```bash
git add .
git commit -m "Initial commit"
```

- `git add .` stages all files
- `git commit` saves them permanently to the repository

---

## 4. Basic Git Workflow

Git follows a three-stage workflow that ensures controlled and reliable version tracking.

---

### 4.1 Working Directory

The working directory is where files are created, edited, or deleted. Changes made here are not tracked until they are added to the staging area.

---

### 4.2 Staging Area (Index)

The staging area is an intermediate step where selected changes are prepared for commit.

```bash
git add filename
```

---

### 4.3 Local Repository

The local repository stores committed snapshots of the project.

```bash
git commit -m "Commit message"
```

---

### 4.4 Three-Stage Workflow

```
Working Directory → Staging Area → Local Repository
```

- Working Directory: Modify files
- Staging Area: Select changes
- Repository: Permanently store changes

---

### 4.5 File States in Git

Git tracks files using different states.

| File State | Description |
|-----------|-------------|
| Untracked | New file not tracked by Git |
| Tracked | File under Git control |
| Modified | File changed but not staged |
| Staged | File added to staging area |
| Committed | File saved in repository |

Check file status using:
```bash
git status
```

---

## Key Takeaways

- Git is a powerful version control system for managing changes
- Proper configuration ensures accurate commit history
- The `.git` directory is the backbone of Git
- The staging area allows selective and safe commits
- Understanding file states helps prevent mistakes and data loss

---

## Next Module

Module 3 will cover:
- Branching and merging
- Viewing commit history
- Undoing changes
- Working with remote repositories

---

End of Module 2: Getting Started with Git
