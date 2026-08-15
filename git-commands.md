# Git Commands Reference

## Setup & Config

### git --version
Checks whether Git is installed and displays the installed version.

Example:
git --version

### git config --global user.name
Sets the name that Git uses for your commits.

Example:
git config --global user.name "Zeba"

### git config --global user.email
Sets the email address that Git uses for your commits.

Example:
git config --global user.email "your-email@example.com"

### git config --global --list
Displays the Git configuration settings.

Example:
git config --global --list


## Basic Workflow

### git init
Initializes the current folder as a new Git repository.

Example:
git init

### git status
Shows the current state of the Git repository.

Example:
git status

### git add
Adds files to the staging area so they can be included in the next commit.

Example:
git add git-commands.md

### git commit
Creates a saved snapshot of the staged changes.

Example:
git commit -m "Add Git commands reference"


## Viewing Changes

### pwd
Shows the current working directory.

Example:
pwd

### ls -la
Lists all files, including hidden files and directories.

Example:
ls -la

### ls -la .git
Shows the files and directories inside Git's hidden .git directory.

Example:
ls -la .git

### cat .git/HEAD
Displays the reference to the current Git branch.

Example:
cat .git/HEAD

### cat .git/config
Displays the configuration stored for the repository.

Example:
cat .git/config
