# Contributing to Civic Issue Management

Please follow this workflow to ensure smooth collaboration.

---

## ✅ Project Setup & Contribution Workflow

### A. Cloning the Repo
- Open the terminal.

**Team members (with write access)** run:
```bash
git clone https://github.com/KODOVERS/civic_issue_management.git
cd civic_issue_management
```

**Everyone else:** click **Fork** on the GitHub repo page, then clone your fork and add this repo as `upstream`:
```bash
git clone https://github.com/<your-username>/civic_issue_management.git
cd civic_issue_management
git remote add upstream https://github.com/KODOVERS/civic_issue_management.git
```
### B. Create a New Branch for Your Work
- Always work in your own feature branch (don’t work directly on main).
```bash
git checkout -b feature-branch-name
```
### C. Make Code Changes locally

### D. Stage & Commit Your Changes
```bash
git add .
git commit -m "Add meaningful commit message describing the change"
```
### E. Keep Your Branch Updated
- Before pushing your branch, ensure you have the latest main branch:
```bash
git checkout main
git pull origin main
git checkout feature-branch-name
git merge main
```
- Working from a fork? Use `git pull upstream main` instead of `git pull origin main`.
### F. Push Your Feature Branch to GitHub
```bash
git push origin feature-branch-name
```
### G. Open a Pull Request (PR)
- Go to GitHub → Your Repo → Pull Requests → New Pull Request
- Select feature-branch-name → main
- Working from a fork? Click **compare across forks**, then set the base repository to `KODOVERS/civic_issue_management` and the head repository to your fork.
- Add description and submit PR for review.
---
### Important Notes
- Do not push directly to main.
- Always work in a feature branch.
- Write meaningful commit messages.
- Pull latest main frequently to avoid merge conflicts.
- Communicate clearly in your PR description.
