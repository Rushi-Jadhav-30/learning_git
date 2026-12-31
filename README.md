# Learning Git

A practical, hands-on repository for learning Git and GitHub workflows: branching, committing, pull requests and merging.

## What this repository practises

- Creating and switching branches (`develop`, `feature`, `feature_1`)
- Making commits with clear messages
- Opening pull requests and merging them into `main`
- Keeping a clean, readable commit history

## Core Git workflow

```bash
# Clone the repository
git clone https://github.com/Rushi-Jadhav-30/learning_git.git
cd learning_git

# Create and switch to a feature branch
git checkout -b feature/my-change

# Stage and commit changes
git add .
git commit -m "feat: describe the change"

# Push the branch and open a pull request on GitHub
git push -u origin feature/my-change
```

After the pull request is reviewed and merged into `main`, update your local copy:

```bash
git checkout main
git pull
```

## Handy commands

| Command | Purpose |
| --- | --- |
| `git status` | See staged and unstaged changes |
| `git diff` | Review unstaged changes |
| `git log --oneline` | View commit history |
| `git branch` | List local branches |
| `git checkout <branch>` | Switch branch |
| `git merge <branch>` | Merge a branch into the current one |

## Author

**Rushikesh Jadhav** — Java Backend Developer (Spring Boot, Kafka, AWS), Pune, India.
GitHub: [@Rushi-Jadhav-30](https://github.com/Rushi-Jadhav-30)
