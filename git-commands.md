# Git Commands Reference

## Setup & Config
------------------
### git --version
Checks whether Git is installed and displays the installed version.

Example:
git --version

---

### git config --global user.name
Sets the name that Git uses for your commits.

Example:
git config --global user.name "Zeba"

---

### git config --global user.email
Sets the email address that Git uses for your commits.

Example:
git config --global user.email "your-email@example.com"

---

### git config --global --list
Displays the Git configuration settings.

Example:
git config --global --list

---

## Basic Workflow
-------------------
### git init
Initializes the current folder as a new Git repository.

Example:
git init

---

### git status
Shows the current state of the Git repository.

Example:
git status

---

### git add
Adds files to the staging area so they can be included in the next commit.

Example:
git add git-commands.md

---

### git commit
Creates a saved snapshot of the staged changes.

Example:
git commit -m "Add Git commands reference"

---

## Viewing Changes
------------------

### pwd
Shows the current working directory.

Example:
pwd

---

### ls -la
Lists all files, including hidden files and directories.

Example:
ls -la

---

### ls -la .git
Shows the files and directories inside Git's hidden .git directory.

Example:
ls -la .git

---

### cat .git/HEAD
Displays the reference to the current Git branch.

Example:
cat .git/HEAD

---

### cat .git/config
Displays the configuration stored for the repository.

Example:
cat .git/config

---

## Additional Git Commands
--------------------------

### git reset
What it does: Removes changes from the staging area or moves the branch pointer depending on the option used.

Example:
git reset HEAD text.txt

---

### git rm
What it does: Removes a tracked file from the working directory and stages the deletion.

Example:
git rm text.txt

---

### git show
What it does: Shows details and changes introduced by a specific commit.

Example:
git show <commit-id>

---

### git remote
What it does: Manages connections to remote repositories.

Example:
git remote -v

---

### git branch -a
What it does: Lists local and remote branches.

Example:
git branch -a

---

## Git Inspection Commands
--------------------------
### git log --oneline
What it does: Shows commit history in a compact format.

Example:
git log --oneline

---

### git diff
What it does: Shows unstaged changes in tracked files.

Example:
git diff

---

### git diff --cached
What it does: Shows changes that are currently staged.

Example:
git diff --cached


## Git Branch Workflow
------------------------

```text
main
 |
 | git checkout -b dev
 ↓
dev
 |
 | Make changes
 | git add .
 | git commit
 ↓
dev
 |
 | git switch main
 | git merge dev
 ↓
main with dev changes


## Typical Branch Workflow
----------------------
git branch
git checkout -b dev
git switch dev
git add .
git commit -m "Make changes on dev branch"
git switch main
git merge dev


## Branching Commands
--------------------

### git branch
Lists all local branches and shows the current branch.


git branch
