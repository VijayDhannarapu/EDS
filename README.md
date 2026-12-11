## 1. Git Commands

### Git Setup

| Command | Explanation |
|---|---|
| `git --version` | Check Git version. |
| `git config --global user.name "Name"` | Set your username. |
| `git config --global user.email "email"` | Set your email. |
| `git config --list` | View Git configuration. |

### Create Repository

| Command | Explanation |
|---|---|
| `git init` | Initialize a new repository. |
| `git clone <url>` | Copy an existing repository. |
| `git status` | Check repository status. |

### Add and Commit

| Command | Explanation |
|---|---|
| `git add filename` | Add a specific file to staging. |
| `git add .` | Stage new and modified files. |
| `git add -A` | Stage all changes. |
| `git commit -m "message"` | Save changes with a message. |
| `git commit -a -m "message"` | Commit tracked file changes. |
| `git log` | View commit history. |
| `git log --oneline` | View short commit history. |

### Git Branches

| Command | Explanation |
|---|---|
| `git branch` | List branches. |
| `git branch branch-name` | Create a new branch. |
| `git checkout branch-name` | Switch branches. |
| `git checkout -b branch-name` | Create and switch branches. |
| `git switch branch-name` | Switch branches. |
| `git switch -c branch-name` | Create and switch branches. |
| `git branch -d branch-name` | Delete a branch. |
| `git branch -m new-name` | Rename current branch. |

### Merge and Compare

| Command | Explanation |
|---|---|
| `git merge branch-name` | Merge another branch. |
| `git diff` | Compare file changes. |
| `git diff --staged` | Compare staged changes. |
| `git show` | Show the latest commit details. |

### Undo Changes

| Command | Explanation |
|---|---|
| `git restore filename` | Discard unstaged changes in a file. |
| `git restore --staged filename` | Unstage a file. |
| `git reset HEAD~1` | Undo the last commit but keep changes unstaged. |
| `git reset --soft HEAD~1` | Undo the last commit but keep changes staged. |
| `git revert commit-id` | Undo a commit with a new commit. |

### Stash Commands

| Command | Explanation |
|---|---|
| `git stash` | Temporarily save changes. |
| `git stash list` | View saved stashes. |
| `git stash apply` | Restore saved changes. |
| `git stash pop` | Restore and remove the latest stash. |
| `git stash drop` | Delete the latest stash. |

### Git Ignore

| Command | Explanation |
|---|---|
| `git check-ignore filename` | Check whether a file is ignored. |
| `git rm --cached filename` | Stop tracking a file but keep it locally. |

---

# 2. Git and GitHub

### Connect Local Repository to GitHub

| Command | Explanation |
|---|---|
| `git remote` | List remote repositories. |
| `git remote -v` | View remote repository URLs. |
| `git remote add origin <url>` | Connect to a GitHub repository. |
| `git remote remove origin` | Remove remote connection. |
| `git remote set-url origin <url>` | Change remote URL. |

### Push Commands

| Command | Explanation |
|---|---|
| `git push` | Upload commits to GitHub. |
| `git push origin main` | Push main branch to GitHub. |
| `git push -u origin main` | Push and set upstream branch. |
| `git push origin branch-name` | Push a specific branch. |
| `git push --all origin` | Push all local branches. |
| `git push --tags` | Push all tags to GitHub. |

### Pull and Fetch Commands

| Command | Explanation |
|---|---|
| `git pull` | Download and integrate remote changes. |
| `git pull origin main` | Pull changes from GitHub main branch. |
| `git fetch` | Download remote changes without merging. |
| `git fetch origin` | Fetch changes from origin. |
| `git fetch --all` | Fetch from all remotes. |

### Clone and Fork

| Command | Explanation |
|---|---|
| `git clone <url>` | Download a GitHub repository. |
| `git clone <url> folder-name` | Clone into a specific folder. |
| `git remote add upstream <url>` | Connect to the original repository. |
| `git fetch upstream` | Get updates from the original repository. |
| `git merge upstream/main` | Merge original repository updates. |

### GitHub Branch Workflow

```bash
# Create a new branch
git branch feature

# Switch to the branch
git switch feature

# Add changes
git add .

# Commit changes
git commit -m "Added new feature"

# Push branch to GitHub
git push -u origin feature
```

### Upload Project to GitHub

```bash
# Initialize Git
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit"

# Set branch name
git branch -M main

# Connect GitHub repository
git remote add origin https://github.com/username/repository.git

# Push project to GitHub
git push -u origin main
```

### Download Latest GitHub Changes

```bash
git pull origin main
```

### GitHub Pull Request Workflow

```bash
# Create a feature branch
git switch -c feature-login

# Add changes
git add .

# Commit changes
git commit -m "Added login feature"

# Push branch
git push -u origin feature-login
```

Then create a Pull Request on GitHub to merge your changes into the main branch.

---
