## Setup & Config

### git init
**What it does:** Initializes a new Git repository in the current directory.

**Example:**
git init

---

### git config --global user.name "<name>"
**What it does:** Sets your Git username globally.

**Example:**
git config --global user.name "Zeba"

---

### git config --global user.email "<email>"
**What it does:** Sets your Git email globally.

**Example:**
git config --global user.email "your@email.com"

---

### git config --list
**What it does:** Displays your current Git configuration.

**Example:**
git config --list

---

## Basic Workflow

### git status
**What it does:** Shows the current branch and the state of files.

**Example:**
git status

---

### git add <file>
**What it does:** Moves a file's changes to the staging area.

**Example:**
git add file.txt

---

### git add .
**What it does:** Stages all changed and new files.

**Example:**
git add .

---

### git commit -m "<message>"
**What it does:** Saves staged changes as a new commit.

**Example:**
git commit -m "Add Git commands"

---

### git log --oneline
**What it does:** Shows commit history in a short format.

**Example:**
git log --oneline

---

### git log --oneline --graph --decorate --all
**What it does:** Shows branches and commit history as a graph.

**Example:**
git log --oneline --graph --decorate --all

---

### git diff
**What it does:** Shows changes that have not been staged.

**Example:**
git diff

---

### git diff --staged
**What it does:** Shows changes currently in the staging area.

**Example:**
git diff --staged

---

### git restore <file>
**What it does:** Discards unstaged changes in a file.

**Example:**
git restore text.txt

---

### git restore --staged <file>
**What it does:** Removes a file from the staging area without deleting its changes.

**Example:**
git restore --staged text.txt

---

### git rm --cached <file>
**What it does:** Removes a file from Git tracking but keeps the file on your computer.

**Example:**
git rm --cached text.txt

---

## Branching

### git branch
**What it does:** Lists local branches and shows the current branch with *.

**Example:**
git branch

---

### git branch <branch-name>
**What it does:** Creates a new branch without switching to it.

**Example:**
git branch feature-1

---

### git branch -M main
**What it does:** Renames the current branch to main.

**Example:**
git branch -M main

---

### git branch -d <branch-name>
**What it does:** Deletes a local branch that has been safely merged.

**Example:**
git branch -d feature-2

---

### git branch -D <branch-name>
**What it does:** Force-deletes a local branch even if it has not been merged.

**Example:**
git branch -D feature-2

---

### git switch <branch-name>
**What it does:** Switches to an existing branch.

**Example:**
git switch main

---

### git switch -c <branch-name>
**What it does:** Creates a new branch and switches to it.

**Example:**
git switch -c feature-login

---

### git checkout <branch-name>
**What it does:** Switches to an existing branch using the older checkout command.

**Example:**
git checkout feature-1

---

### git checkout -b <branch-name>
**What it does:** Creates a new branch and switches to it.

**Example:**
git checkout -b feature-login

---

## Remote & GitHub

### git remote -v
**What it does:** Shows the remote repositories connected to your local repository.

**Example:**
git remote -v

---

### git remote add origin <URL>
**What it does:** Connects your local repository to a remote repository named origin.

**Example:**
git remote add origin git@github.com:username/repository.git

---

### git push origin main
**What it does:** Pushes the local main branch to your GitHub repository.

**Example:**
git push origin main

---

### git push -u origin main
**What it does:** Pushes main and sets origin/main as its upstream tracking branch.

**Example:**
git push -u origin main

---

### git push origin <branch-name>
**What it does:** Pushes a specific local branch to GitHub.

**Example:**
git push origin feature-1

---

### git fetch origin
**What it does:** Downloads changes from GitHub without merging them into your current branch.

**Example:**
git fetch origin

---

### git pull origin main
**What it does:** Fetches changes from GitHub and integrates them into your local main branch.

**Example:**
git pull origin main

---

### git clone <URL>
**What it does:** Copies a remote GitHub repository to your local machine.

**Example:**
git clone git@github.com:octocat/Spoon-Knife.git

---

### git remote add upstream <URL>
**What it does:** Adds the original repository as an upstream remote after forking.

**Example:**
git remote add upstream git@github.com:original-owner/repository.git

---

### git fetch upstream
**What it does:** Downloads the latest changes from the original repository without merging them.

**Example:**
git fetch upstream

---

### git merge upstream/main
**What it does:** Merges the latest main branch from the original repository into your local main branch.

**Example:**
git merge upstream/main

---

### Fork
**What it does:** Creates your own copy of another user's GitHub repository under your GitHub account.

**Example:**
Fork the repository using the **Fork** button on GitHub.

---

## Merging

### git merge <branch-name>
**What it does:** Merges another branch into the current branch.

**Example:**
git switch main
git merge feature-login

---

### git merge --no-ff <branch-name>
**What it does:** Forces Git to create a merge commit even when a fast-forward merge is possible.

**Example:**
git merge --no-ff feature-login

---

### git merge --squash <branch-name>
**What it does:** Combines all changes from a branch into the staging area without automatically creating a merge commit.

**Example:**
git merge --squash feature-profile
git commit -m "Add profile feature"

---

### git merge --abort
**What it does:** Cancels an ongoing merge and returns to the state before the merge.

**Example:**
git merge --abort

---

### Fast-Forward Merge
**What it does:** Moves the branch pointer forward when the current branch has no new commits.

**Example:**
main → feature → main

---

### Merge Conflict
**What it does:** Happens when Git cannot automatically combine conflicting changes from different branches.

**Example:**
git status
git add <file>
git commit -m "Resolve merge conflict"

---

## Rebasing

### git rebase <branch-name>
**What it does:** Replays your branch's commits on top of another branch.

**Example:**
git switch feature-dashboard
git rebase main

---

### git rebase --continue
**What it does:** Continues a rebase after resolving a conflict.

**Example:**
git add <file>
git rebase --continue

---

### git rebase --abort
**What it does:** Cancels an ongoing rebase.

**Example:**
git rebase --abort

---

## Stash

### git stash
**What it does:** Temporarily saves tracked uncommitted changes.

**Example:**
git stash

---

### git stash -u
**What it does:** Temporarily saves tracked and untracked changes.

**Example:**
git stash -u

---

### git stash list
**What it does:** Lists all saved stashes.

**Example:**
git stash list

---

### git stash pop
**What it does:** Applies the latest stash and removes it from the stash list.

**Example:**
git stash pop

---

### git stash apply
**What it does:** Applies the latest stash but keeps it in the stash list.

**Example:**
git stash apply

---

### git stash apply stash@{1}
**What it does:** Applies a specific stash but keeps it in the stash list.

**Example:**
git stash apply stash@{1}

---

## Cherry Pick

### git cherry-pick <commit-id>
**What it does:** Applies the changes from one specific commit to the current branch as a new commit.

**Example:**
git switch main
git cherry-pick abc1234

---

### git cherry-pick --continue
**What it does:** Continues a cherry-pick after resolving a conflict.

**Example:**
git add <file>
git cherry-pick --continue

---

### git cherry-pick --abort
**What it does:** Cancels an ongoing cherry-pick.

**Example:**
git cherry-pick --abort

---

## Reset

### git reset --soft HEAD~1
**What it does:** Moves HEAD back one commit but keeps the changes staged.

**Example:**
git reset --soft HEAD~1

---

### git reset --mixed HEAD~1
**What it does:** Moves HEAD back one commit, unstages the changes, but keeps them in the working directory.

**Example:**
git reset --mixed HEAD~1

---

### git reset --hard HEAD~1
**What it does:** Moves HEAD back one commit and resets the staging area and working directory.

**Example:**
git reset --hard HEAD~1

---

## Revert

### git revert <commit-id>
**What it does:** Creates a new commit that reverses an earlier commit while keeping the original commit in history.

**Example:**
git revert abc1234

---

### git revert --continue
**What it does:** Continues a revert after resolving a conflict.

**Example:**
git add <file>
git revert --continue

---

### git revert --abort
**What it does:** Cancels an ongoing revert.

**Example:**
git revert --abort

---

## Reset vs Revert

### git reset
**What it does:** Moves the branch or HEAD backward and can rewrite history.

**Example:**
git reset --soft HEAD~1

---

### git revert
**What it does:** Creates a new commit to undo an earlier commit without removing the original commit from history.

**Example:**
git revert <commit-id>

---

## Quick Memory Reference

### clone
**What it means:** GitHub → Local

### push
**What it means:** Local → GitHub

### fetch
**What it means:** GitHub → Local remote-tracking branches

### pull
**What it means:** GitHub → Local + integrate

### branch
**What it means:** Creates another line of development

### merge
**What it means:** Combines branches

### rebase
**What it means:** Replays commits on a new base

### stash
**What it means:** Temporarily saves unfinished work

### cherry-pick
**What it means:** Takes ONE specific commit

### reset
**What it means:** Rewrites or moves local history

### revert
**What it means:** Creates a new commit to undo an old commit
