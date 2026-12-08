# Git Command Quest — Interactive Git Trainer

An interactive, single-file visual Git trainer that teaches the essential daily Git workflow through a 10-step guided quest, a live 4-zone visual workspace, and a simulated terminal.

## Features

- **10-Step Guided Curriculum**: Progresses from creating a project folder to inspecting diffs and reviewing commit history.
- **Live 4-Zone Visual Workspace**: Watch files and commits move in real time across:
  1. **Working Directory** (Unstaged)
  2. **Staging Area** (Staged)
  3. **Local Repository** (`.git`)
  4. **Remote Repo (`origin`)** with an animated connection bar
- **Interactive Terminal**: Type commands directly into a simulated `git-bash` prompt with instant validation, contextual feedback, hints, and an option to reveal the answer.
- **Progress & Cheat Sheet**: Includes a progress bar, clickable step indicators for unlocked steps, a restart button, and a completion modal with a Git command cheat sheet.

## Curriculum Overview

| Step | Topic | Focus |
| --- | --- | --- |
| 1 | Setup | Create a project folder (`mkdir`) |
| 2 | Initialization | Initialize a Git repository (`git init`) |
| 3 | Branching | Create and switch to a new branch (`git switch -c` / `git checkout -b`) |
| 4 | Staging vs Unstaged | Stage a modified file (`git add`) |
| 5 | Committing | Commit staged changes (`git commit -m`) |
| 6 | Remote Link | Link a remote repository (`git remote add origin`) |
| 7 | Uploading | Push local commits to the remote branch (`git push`) |
| 8 | Syncing Updates | Pull latest changes from remote (`git pull`) |
| 9 | History | Inspect commit history (`git log` / `git log --oneline`) |
| 10 | Inspecting Changes | View unstaged file changes (`git diff`) |

## Getting Started

No build tools or package installation are required.

1. Clone or download this repository.
2. Open [`index.html`](index.html) in any modern web browser.

> **Note:** An active internet connection is used to load Tailwind CSS (via CDN) and Google Fonts (`Inter` and `JetBrains Mono`).

## Project Structure

```text
git commands/
├── index.html   # Complete application (UI, styles, visual workspace, and lesson logic)
└── README.md    # Project documentation
```
