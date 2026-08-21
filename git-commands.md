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

### git log --online --decorate --graph -all -n
what it does: text-based visual tree of the last n commits across all branches

Example :
git log --oneline --decorate --graph -all -5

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

### git branch
**What it does:** Lists all local branches and shows the current branch.

**Example:**
git branch

---

### git branch <branch-name>
**What it does:** Creates a new branch without switching to it.

**Example:**
git branch feature-1

---

### git checkout -b <branch-name>
**What it does:** Creates a new branch and switches to it.

**Example:**
git checkout -b feature-1

---

### git checkout <branch-name>
**What it does:** Switches to an existing branch.

**Example:**
git checkout main

---

### git switch <branch-name>
**What it does:** Switches to an existing branch.

**Example:**
git switch feature-1

---

### git switch -c <branch-name>
**What it does:** Creates a new branch and switches to it in one command.

**Example:**
git switch -c feature-2

---

### git merge <branch-name>
**What it does:** Merges another branch into the current branch.

**Example:**
git switch main
git merge feature-1

---

### git branch -d <branch-name>
**What it does:** Deletes a local branch that has already been merged.

**Example:**
git branch -d feature-2

---

### git branch -D <branch-name>
**What it does:** Force deletes a local branch even if it has not been merged.

**Example:**
git branch -D feature-2

-------------

## GitHub Practice

This change was made directly on GitHub and pulled to my local repository.

### git log --oneline --all --graph
**What it does:** Shows the commit history of all branches in a compact graphical format.

**Example:**
git log --oneline --all --graph

---

## Branching Commands

### git branch
**What it does:** Lists all local branches and shows the current branch.

**Example:**
git branch

### git branch <branch-name>
**What it does:** Creates a new branch without switching to it.

**Example:**
git branch feature-1

### git checkout -b <branch-name>
**What it does:** Creates a new branch and switches to it.

**Example:**
git checkout -b feature-1

### git checkout <branch-name>
**What it does:** Switches to an existing branch.

**Example:**
git checkout main

### git switch <branch-name>
**What it does:** Switches to an existing branch.

**Example:**
git switch feature-1

### git switch -c <branch-name>
**What it does:** Creates a new branch and switches to it in one command.

**Example:**
git switch -c feature-2

### git merge <branch-name>
**What it does:** Merges another branch into the current branch.

**Example:**
git switch main
git merge feature-1

### git branch -d <branch-name>
**What it does:** Deletes a local branch that has been merged.

**Example:**
git branch -d feature-2

### git log --oneline --all --graph
**What it does:** Shows the commit history of all branches in a compact graph.

**Example:**
git log --oneline --all --graph

---------------------

## GitHub & Remote Commands

### git remote -v
**What it does:** Shows the remote repositories connected to the local repository.

**Example:**
git remote -v

### git remote add origin <URL>
**What it does:** Connects the local repository to a remote GitHub repository.

**Example:**
git remote add origin git@github.com:username/repository.git

### git remote set-url origin <URL>
**What it does:** Changes the URL of an existing remote repository.

**Example:**
git remote set-url origin git@github.com:username/repository.git

### git push origin main
**What it does:** Pushes the local main branch to the GitHub remote.

**Example:**
git push origin main

### git push -u origin main
**What it does:** Pushes the main branch and sets origin/main as its upstream tracking branch.

**Example:**
git push -u origin main

### git push -u origin <branch-name>
**What it does:** Pushes a new local branch to GitHub and sets its upstream tracking branch.

**Example:**
git push -u origin feature-1

### git fetch
**What it does:** Downloads changes from the remote repository without merging them.

**Example:**
git fetch origin

### git pull
**What it does:** Downloads remote changes and merges them into the current branch.

**Example:**
git pull origin main

### git clone <URL>
**What it does:** Copies a remote GitHub repository to your local machine with its history.

**Example:**
git clone git@github.com:username/repository.git

---------------

## Forking Commands

### git remote add upstream <URL>
**What it does:** Adds the original repository as an upstream remote after forking.

**Example:**
git remote add upstream git@github.com:original-owner/repository.git

### git fetch upstream
**What it does:** Downloads the latest changes from the original repository without merging them.

**Example:**
git fetch upstream

### git merge upstream/main
**What it does:** Merges the latest main branch from the original repository into the local main branch.

**Example:**
git merge upstream/main

### git push origin main
**What it does:** Pushes the updated local main branch to your GitHub fork.

**Example:**
git push origin main


Day 24 – Advanced Git Commands

Git Merge

git merge <branch>

What it does: Merges another branch into the current branch.

Example:

git merge feature-login

git merge --no-ff <branch>

What it does: Forces Git to create a merge commit even when a fast-forward merge is possible.

Example:

git merge --no-ff feature-login

git merge --squash <branch>

What it does: Combines all changes from a branch into the current branch without automatically creating a commit.

Example:

git merge --squash feature-profile
git commit -m "Add user profile feature"

git merge --abort

What it does: Cancels an ongoing merge and returns to the state before the merge.

Example:

git merge --abort

Git Rebase

git rebase <branch>

What it does: Replays the current branch's commits on top of another branch.

Example:

git rebase main

Git Stash

git stash

What it does: Temporarily saves tracked uncommitted changes and cleans the working directory.

Example:

git stash

git stash -u

What it does: Temporarily saves both tracked and untracked changes.

Example:

git stash -u

git stash list

What it does: Displays all saved stashes.

Example:

git stash list

git stash pop

What it does: Applies the latest stash and removes it from the stash list.

Example:

git stash pop

git stash apply

What it does: Applies the latest stash but keeps it in the stash list.

Example:

git stash apply

git stash apply stash@{1}

What it does: Applies a specific stash while keeping it in the stash list.

Example:

git stash apply stash@{1}

git stash clear

What it does: Deletes all saved stashes.

Example:

git stash clear

Git Cherry-Pick

git cherry-pick <commit-id>

What it does: Applies the changes from a specific commit to the current branch and creates a new commit.

Example:

git cherry-pick a1b2c3d

git cherry-pick --continue

What it does: Continues a cherry-pick after resolving a conflict.

Example:

git cherry-pick --continue

git cherry-pick --abort

What it does: Cancels an ongoing cherry-pick and returns to the previous state.

Example:

git cherry-pick --abort

Merge Conflict

git status

What it does: Shows which files have conflicts during a merge.

Example:

git status

git add <file>

What it does: Marks a resolved conflict as resolved.

Example:

git add conflict.txt

git commit

What it does: Completes the merge after resolving and staging all conflicts.

Example:

git commit -m "Resolve merge conflict"

Git History

git log --oneline

What it does: Shows commit history in a short one-line format.

Example:

git log --oneline

git log --oneline --graph --decorate --all

What it does: Shows the complete commit and branch history in a compact graphical format.

Example:

git log --oneline --graph --decorate --all

Git Diff

git diff

What it does: Shows changes that have not yet been staged.

Example:

git diff

git diff --cached

What it does: Shows changes that are currently staged for commit.

Example:

git diff --cached
