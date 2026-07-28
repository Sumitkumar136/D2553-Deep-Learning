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