# My Project
# Git Workflow Project

## Task 1: Repository Setup
### What I did
- Configured global Git identity (name and email).
- Initialized a local repository and linked it to GitHub.

### Evidence
<img width="1353" height="759" alt="task1-git-init" src="https://github.com/user-attachments/assets/8264118f-d554-4b57-a3d4-ba5ec665d1c9" />


## Task 2: Staging and Committing
### What I did
- Created `app.py` and `README.md`.
- Used `git add` to selectively stage and commit them with atomic messages (`feat:` and `docs:`).

### Evidence
<img width="1334" height="717" alt="task2-commits" src="https://github.com/user-attachments/assets/8c62dabb-dd0f-4aa3-8413-ed304c9ed98b" />


## Task 3: Branching and Isolation
### What I did
- Created a branch named `feature/update-app`.
- Made and committed a change to `app.py` in isolation.

### Evidence
<img width="1354" height="717" alt="task3-branching" src="https://github.com/user-attachments/assets/d90b32a7-35d9-40cd-b40e-32d6f2391fea" />


## Task 4: Merging and Conflict Resolution
### What I did
- Merged `feature/update-app` into `main`.
- Encountered a merge conflict in `app.py`.
- Manually edited the file to remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) and committed the resolved merge.

### Evidence
<img width="1335" height="715" alt="task4-conflict" src="https://github.com/user-attachments/assets/7ee6345b-9f97-41f6-bb98-36cf2125494b" />

This line is for the Pull Request.


## Task 5: Remote Collaboration
### What I did
- Pushed local branches to GitHub.
- Created a Pull Request from `feature/readme-update` to `main` on GitHub and successfully merged it.

### Evidence
<img width="1350" height="714" alt="task5-push" src="https://github.com/user-attachments/assets/78bbd722-79d8-40c1-8846-2aac817293d9" />
<img width="1356" height="674" alt="task5-merged-pr" src="https://github.com/user-attachments/assets/cd1b7ac8-21c3-4327-b006-6562e912fc58" />


## Task 6: Repository Hygiene
### What I did
- Created a `.gitignore` to exclude `*.log` files and `node_modules/`.
- Created and pushed an annotated tag `v1.0`.
- Created a test Issue and published a Release on GitHub.

### Evidence
<img width="1338" height="404" alt="task6-hygiene" src="https://github.com/user-attachments/assets/77c2d3ee-285d-453e-ba44-42d48db66810" />
<img width="1351" height="662" alt="task6-release" src="https://github.com/user-attachments/assets/232abeb0-0148-45ae-9d02-2867c4c4be5f" />




## Branching Strategy
For this project, I used a feature-branch workflow:
- The `main` branch holds the stable, production-ready code.
- New features are developed on separate branches (e.g., `feature/update-app`).
- Once a feature is complete, it is pushed to GitHub and merged into `main` via a Pull Request.
- Merge conflicts were resolved manually by editing the conflicting file, removing the Git conflict markers, and committing the resolution.
