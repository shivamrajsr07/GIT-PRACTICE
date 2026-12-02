# 🚀 GIT-PRACTICE
### A Complete Hands-on Journey Through Git & GitHub

<p align="center">
  <b>Learn Git. Understand Version Control. Build Like a Developer.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Git-Version%20Control-orange?logo=git" />
  <img src="https://img.shields.io/badge/GitHub-Repository-black?logo=github" />
  <img src="https://img.shields.io/badge/Tasks-17%2F17-success" />
  <img src="https://img.shields.io/badge/Platform-macOS-lightgrey?logo=apple" />
</p>

---

## 👨‍💻 Author

**Shivam Raj**

- GitHub: [@shivamrajsr07](https://github.com/shivamrajsr07)
- LinkedIn: [impressiveboy](https://www.linkedin.com/in/impressiveboy)
- Repository: [GIT-PRACTICE](https://github.com/shivamrajsr07/GIT-PRACTICE)

---

## 📌 About This Project

Welcome to my Git and GitHub practical repository!

This project documents my hands-on learning journey through **17 essential Git tasks**, starting from initializing a repository to understanding advanced operations such as `git reset`, `git revert`, and `git reflog`.

Instead of simply memorizing commands, the goal was to understand:

- What each Git command does.
- Why developers use it.
- How Git tracks changes.
- How branches support collaborative development.
- How to undo mistakes safely.
- How developers manage code in real-world projects.

All practical Git operations and commits were performed through the Terminal on macOS.

---

## 🎯 Learning Objectives

By completing this project, I learned how to:

- Initialize and configure a Git repository.
- Track files and manage the staging area.
- Write meaningful commits.
- Understand Git history.
- Create, switch and merge branches.
- Compare commits and branches.
- Investigate changes using `git blame`.
- Temporarily save unfinished work using Git stash.
- Discard unwanted modifications.
- Understand reset versus revert.
- Recover previous repository references using reflog.
- Connect a local repository with GitHub.

---

# 📚 Complete Practical: 17 Tasks

## 🟢 Phase 1: Git Fundamentals

Learn the basic building blocks of version control.

| Task | Topic | Commands |
|---|---|---|
| 01 | Initialize Git Repository | `git init` |
| 02 | Configure Git Identity | `git config` |
| 03 | Create `.gitignore` | `git check-ignore` |
| 04 | Create Meaningful Commits | `git add`, `git commit` |
| 05 | Understand Staging Area | `git status`, `git diff` |

### What did I learn?

- What is a Git repository?
- What is the hidden `.git` directory?
- Why do commits need an author?
- Why should sensitive files be ignored?
- What is the difference between working directory, staging area and repository?

## 🟡 Phase 2: Git History & Branching

Understand how developers track and organize code changes.

| Task | Topic | Commands |
|---|---|---|
| 06 | View Commit History | `git log` |
| 07 | Filter Commits by Author | `git log --author` |
| 08 | View File History | `git log -p` |
| 09 | Create and Merge Branches | `git switch`, `git merge` |
| 10 | Compare Two Commits | `git diff A B` |
| 11 | Compare Two Branches | `git diff main..feature` |
| 12 | Track Line-Level Changes | `git blame` |

### What did I learn?

- How Git maintains commit history.
- Why feature branches are important.
- What is a fast-forward merge?
- How to inspect previous file versions.
- How to identify the commit responsible for a change.

## 🔴 Phase 3: Undo, Recovery & Advanced Git

Learn how to handle mistakes and manage unfinished work.

| Task | Topic | Commands |
|---|---|---|
| 13 | Git Stash | `git stash push`, `list`, `pop`, `drop` |
| 14 | Discard Local Changes | `git restore` |
| 15 | Undo a Commit | `git reset --soft` |
| 16 | Reverse a Commit | `git revert` |
| 17 | Recover Previous References | `git reflog` |

### What did I learn?

- How to temporarily save unfinished work.
- How to discard unwanted changes.
- How to remove a local commit without losing staged work.
- How to reverse a commit without deleting its history.
- How to locate previous commit references.

---

# 🧠 Understanding Git Architecture

One of the most important concepts in Git is understanding how changes move through the system.

```text
              WORKING DIRECTORY
             (Write / Modify Files)
                      |
                      |
                  git add
                      |
                      ▼
                STAGING AREA
             (Prepare Changes)
                      |
                      |
                 git commit
                      |
                      ▼
               LOCAL REPOSITORY
              (Commit History)
                      |
                      |
                  git push
                      |
                      ▼
              REMOTE REPOSITORY
                   GitHub
```

### The three important areas

| Area | Meaning |
|---|---|
| Working Directory | Where developers create and modify files |
| Staging Area | Where selected changes are prepared for a commit |
| Local Repository | Where Git stores committed snapshots |

**Remember:** `git add` stages changes. `git commit` saves them locally. `git push` uploads commits to a remote repository.

---

# 🌿 Branching Strategy Used in This Project

Branches allow developers to work on different features without directly modifying the main development branch.

### Branch structure

```text
                    main
                      |
              Initial Project
                      |
              Project Documentation
                      |
                Greeting Function
                      |
              Application Configuration
                      |
                Git Learning Notes
                      |
                 Login Feature
                    /   \
                   /     \
                  /       \
          feature/login   feature/dashboard
                              |
                       Dashboard Feature
                              |
                       Reset Demonstration
                              |
                       Revert Demonstration
                              |
                       Revert Commit
```

### Branches created

| Branch | Purpose |
|---|---|
| `main` | Main project branch, including the login feature |
| `feature/login` | Login feature development |
| `feature/dashboard` | Dashboard feature and additional Git demonstrations |

### Branch commands

```bash
# View branches
git branch

# Create and switch to a branch
git switch -c feature/login

# Switch to main
git switch main

# Merge a feature branch
git merge feature/login

# Compare branches
git diff main..feature/dashboard
```

**Why use feature branches?**

In professional software teams, developers work on separate features, test them and then integrate their work through code review and merging.

---

# ⚡ Important Git Commands Cheat Sheet

### Repository Setup

```bash
git init
git status
git branch -m main
git config --global user.name "Shivam Raj"
git config --global user.email "shivamraj.connect@gmail.com"
```

### File Management

```bash
git add .
git add README.md
git status
git diff
git diff --staged
git restore README.md
```

### Commit Management

```bash
git commit -m "Meaningful message"
git log
git log --oneline
git log --oneline --graph --decorate --all
git log --author="Shivam Raj"
```

### Branch Management

```bash
git branch
git switch -c feature/example
git switch main
git merge feature/example
git diff main..feature/example
```

### Advanced Operations

```bash
git stash push -m "Temporary work"
git stash list
git stash pop
git stash apply
git stash drop stash@{0}

git reset --soft HEAD~1
git reset --mixed HEAD~1
git revert HEAD
git reflog
git blame src/app.py
```

---

# ⚖️ Important Differences You Must Remember

## 1. Git Restore vs Reset vs Revert

| Command | Main purpose |
|---|---|
| `git restore` | Restore file content and discard local modifications |
| `git reset` | Move the current branch reference |
| `git revert` | Create a new commit that reverses an earlier commit |

## 2. Git Reset Modes

| Mode | Result |
|---|---|
| `--soft` | Changes remain staged |
| `--mixed` | Changes remain unstaged |
| `--hard` | Resets the working tree and staging area, potentially discarding changes |

## 3. Git Stash Operations

| Command | What it does |
|---|---|
| `git stash push` | Save tracked changes |
| `git stash list` | View saved stashes |
| `git stash pop` | Restore and remove the stash if successful |
| `git stash apply` | Restore but keep the stash |
| `git stash drop` | Delete a stash entry |

---

# 🗂️ Project Directory Structure

```text
GIT-PRACTICE/
│
├── .gitignore
├── README.md
│
├── src/
│   ├── app.py
│   ├── config.py
│   ├── login.py
│   └── dashboard.py
│
└── docs/
    └── notes.md
```

### Why this structure?

- `src/` contains application source code.
- `docs/` contains project documentation.
- `.gitignore` prevents selected unnecessary files from being tracked.
- `README.md` explains the project to visitors and contributors.

This separation makes the project easier to navigate and maintain.

---

# 🏢 How Git Is Used in Real Companies

A typical development workflow:

```text
        Developer receives a task
                   |
                   ▼
          Create feature branch
                   |
                   ▼
             Write code
                   |
                   ▼
          Test and review changes
                   |
                   ▼
           Stage and commit
                   |
                   ▼
          Push to GitHub/GitLab
                   |
                   ▼
            Create Pull Request
                   |
                   ▼
              Code Review
                   |
                   ▼
              Merge to main
                   |
                   ▼
            Build and Deploy
```

Git is widely used in software development, DevOps, CI/CD pipelines, infrastructure automation and team collaboration.

---

# 📖 What I Practised

- [x] Repository initialization
- [x] Git identity configuration
- [x] `.gitignore`
- [x] Meaningful commits
- [x] Staging area
- [x] Commit history
- [x] Author filtering
- [x] File history
- [x] Branching and merging
- [x] Commit comparison
- [x] Branch comparison
- [x] Git blame
- [x] Git stash
- [x] Git restore
- [x] Git reset
- [x] Git revert
- [x] Git reflog

**17 / 17 practical tasks completed locally.**

---

# 🚀 Future Learning Roadmap

The next concepts to explore:

1. GitHub Pull Requests and code reviews.
2. Merge conflicts and conflict resolution.
3. Git rebase and interactive rebase.
4. Cherry-pick commits.
5. Git tags and releases.
6. GitHub Actions and CI/CD.
7. Branch protection rules.
8. Git hooks.
9. Git workflows used in production teams.

---

# 👨‍💻 About the Author

**Shivam Raj**

Computer Science & Engineering student interested in DevOps, Cloud Computing, Infrastructure Automation and Software Engineering.

I created this repository to strengthen my practical understanding of Git and version control through hands-on exercises.

### Connect with me

- GitHub: https://github.com/shivamrajsr07
- LinkedIn: https://www.linkedin.com/in/impressiveboy

---

<p align="center">
  <b>Built with curiosity, practice and consistency.</b>
  <br/>
  ⭐ If this repository helps you understand Git, feel free to explore it!
</p>

**Author: Shivam Raj**  
**Project: GIT-PRACTICE**  
**Learning by doing.**
