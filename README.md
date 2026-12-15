# Task : Build a Version-Controlled DevOps Project with Git

## Project Overview
This project demonstrates how to manage a DevOps project using Git and GitHub version control best practices.

## Objective
Manage a DevOps project using Git best practices, including repository initialization, branching, commits, pull requests, merging, tagging, and documentation.

## Tools Used
- Git
- GitHub
- Visual Studio Code

## Project Structure

```text
DevOps-Git-Project/
│
├── docs/
│   └── task-documentation.md
│
├── screenshots/
│
├── .gitignore
├── README.md
└── index.html
```

## Branches Created

- **main:** Main project branch.
- **dev:** Development branch.
- **feature:** Feature development branch.

## Tasks Completed

### 1. Git Repository Initialization
- Initialized a local Git repository using `git init`.
- Added project files using `git add`.
- Committed files using `git commit`.

### 2. Branch Creation
Created three branches:
- main
- dev
- feature

### 3. Pull Requests and Merging
- Created a Pull Request from feature to dev.
- Successfully merged feature into dev.
- Created a Pull Request from dev to main.
- Successfully merged dev into main.

### 4. README Documentation
Created this README.md file to explain the project structure, objectives, tools, and workflow.

### 5. Git Ignore
Created a `.gitignore` file to exclude unnecessary files from version control.

### 6. Git Tags
- Created Git tag `v1.0`.
- Pushed the tag to the GitHub repository.

### 7. Markdown Documentation
Created `docs/task-documentation.md` to document all completed tasks.

### 8. Project Screenshots
Uploaded project screenshots into the `screenshots/` folder.

## Important Git Commands

```bash
git init
git add .
git commit -m "Initial project setup"
git branch
git checkout -b dev
git checkout -b feature
git push origin main
git push origin dev
git push origin feature
git tag -a v1.0 -m "First release"
git push origin v1.0
git status
```

## Project Outcome

Successfully completed a version-controlled DevOps project using Git and GitHub. Learned repository management, branching strategies, pull requests, merging, tagging, and Markdown documentation.

## Author

Ankitha Gorantala

## GitHub Repository

https://github.com/Ankithagorantala/DevOps-Git-Project
