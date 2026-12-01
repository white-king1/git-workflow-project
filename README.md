# My Project
# Git Workflow Project

## Task 1: Repository Setup
### What I did
- Configured global Git identity (name and email).
- Initialized a local repository and linked it to GitHub.

### Evidence
![Task 1](../screenshots/task1-git-init.png)

## Task 2: Staging and Committing
### What I did
- Created `app.py` and `README.md`.
- Used `git add` to selectively stage and commit them with atomic messages (`feat:` and `docs:`).

### Evidence
![Task 2](../screenshots/task2-commits.png)

## Task 3: Branching and Isolation
### What I did
- Created a branch named `feature/update-app`.
- Made and committed a change to `app.py` in isolation.

### Evidence
![Task 3](../screenshots/task3-branching.png)

## Task 4: Merging and Conflict Resolution
### What I did
- Merged `feature/update-app` into `main`.
- Encountered a merge conflict in `app.py`.
- Manually edited the file to remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) and committed the resolved merge.

### Evidence
![Task 4](../screenshots/task4-conflict.png)
This line is for the Pull Request.


## Task 5: Remote Collaboration
### What I did
- Pushed local branches to GitHub.
- Created a Pull Request from `feature/readme-update` to `main` on GitHub and successfully merged it.

### Evidence
![Task 5 Terminal](../screenshots/task5-push.png)
![Task 5 Merged PR](../screenshots/task5-merged-pr.png)
