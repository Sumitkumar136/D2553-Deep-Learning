# Project Setup Guide

This document explains all the terminal commands required to set up and run the project.

---

## Step 1: Check Python Version

### Command

```bash
python --version
```

### What it does

- Checks whether Python is installed on your system.
- Displays the installed Python version.
- Ensures the correct version is available before creating a virtual environment.

### Example Output

```
Python 3.12.4
```

---

## Step 2: Create a Virtual Environment

### Command

```bash
python -m venv v53
```

### What it does

- Creates a new Python virtual environment.
- The environment folder will be named **v53**.
- All Python packages for this project will be installed inside this environment.
- This keeps project dependencies separate from the global Python installation.

### Folder Created

```
v53/
```

---

## Step 3: Activate the Virtual Environment

### Command (PowerShell)

```powershell
v53/Scripts/Activate.ps1
```

### What it does

- Activates the virtual environment.
- After activation, any Python packages installed using `pip` will be installed only inside this project.
- Your terminal prompt usually changes to indicate the environment is active.

### Example

Before activation

```
PS C:\Project>
```

After activation

```
(v53) PS C:\Project>
```

---

## Step 4: Initialize Git Repository

### Command

```bash
git init
```

### What it does

- Initializes a new Git repository.
- Creates a hidden `.git` folder.
- Starts version control for the project.
- Allows tracking changes, creating commits, and pushing the project to GitHub.

### Folder Created

```
.git/
```

---

## Step 5: Install Required Python Packages

### Command

```bash
pip install -r requirements.txt
```

---

## Step 6: Check Git Repository Status

### Command

```bash
git status
```

### What it does

- Shows the current status of your Git repository.
- Displays which files are:
  - Modified
  - Newly created (Untracked)
  - Staged for commit
- Helps you verify what changes will be included in the next commit.

### Example Output

```
On branch master

No commits yet

Untracked files:
  README.md
  backend/
  frontend/
```

---

## Step 7: Add Files to the Staging Area

### Command

```bash
git add .
```

### What it does

- Adds all new, modified, and deleted files from the current directory to the Git staging area.
- The `.` (dot) means **add everything in the current project folder**.
- Files added to the staging area are ready to be committed.

### Example

Before running:

```
Modified:
    app.py

Untracked:
    README.md
```

After running:

```
Changes to be committed:
    app.py
    README.md
```

---

## Step 8: Create the First Commit

### Command

```bash
git commit -m "1. setup completed"
```

### What it does

- Saves a snapshot of all staged files into the Git repository.
- The `-m` option lets you write a commit message directly from the terminal.
- The commit message should briefly describe the changes made.

### Explanation of the Command

```bash
git commit
```

Creates a new commit.

```bash
-m
```

Allows you to provide the commit message without opening a text editor.

```text
"1. setup completed"
```

This is the commit message that describes what was completed in this commit.

---

## Step 7: View Commit History

### Command

```bash
git log --oneline
```

### What it does

- Displays the commit history in a compact, one-line format.
- Shows each commit's short hash and commit message.
- Useful for quickly reviewing previous commits.
- Helps identify commit IDs for operations like `git checkout`, `git reset`, or `git revert`.

### Example Output

```text
a1b2c3d 1. setup completed
d4e5f6g 2. added authentication
h7i8j9k 3. fixed login bug
```

---


### Example Output

```
[master (root-commit) a1b2c3d] 1. setup completed
 25 files changed, 1200 insertions(+)
 create mode 100644 README.md
 create mode 100644 backend/app.py
```

---

# Updated Complete Setup Commands

Run the following commands in order:

```bash
python --version

python -m venv v53

v53/Scripts/Activate.ps1

git init

pip install -r requirements.txt

git status

git log --oneline

git add .

git commit -m "1. setup completed"
```

---

# Updated Summary

| Step | Command                              | Purpose                                        |
| ---- | ------------------------------------ | ---------------------------------------------- |
| 1    | `python --version`                   | Check the installed Python version             |
| 2    | `python -m venv v53`                 | Create a virtual environment                   |
| 3    | `v53/Scripts/Activate.ps1`           | Activate the virtual environment               |
| 4    | `git init`                           | Initialize a Git repository                    |
| 5    | `pip install -r requirements.txt`    | Install project dependencies                   |
| 6    | `git status`                         | Check the current status of the Git repository |
| 7    | `git log --oneline`                  | View commit history in one line                |
| 8    | `git add .`                          | Stage all project files                        |
| 9    | `git commit -m "1. setup completed"` | Save the staged changes as a commit            |


### What it does

- Reads the `requirements.txt` file.
- Installs all the Python libraries listed in the file.
- Ensures every developer working on the project has the same package versions.

### Example

If `requirements.txt` contains:

```
fastapi
uvicorn
numpy
pandas
```

Then running the command installs all these packages automatically.

---

# Complete Setup Commands

Run the following commands one by one:

```bash
python --version

python -m venv v53

v53/Scripts/Activate.ps1

git init

pip install -r requirements.txt
```

---

# Summary

| Command | Purpose |
|----------|---------|
| `python --version` | Check installed Python version |
| `python -m venv v53` | Create a virtual environment |
| `v53/Scripts/Activate.ps1` | Activate the virtual environment |
| `git init` | Initialize a Git repository |
| `pip install -r requirements.txt` | Install all required project dependencies |

---

# Notes

- Always activate the virtual environment before running the project.
- Install dependencies after activating the environment.
- Commit your project using Git after making changes.