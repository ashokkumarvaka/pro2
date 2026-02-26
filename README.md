# Git Practice Repository

This folder is for practicing Git commands step-by-step.

## Getting Started

1. Open a terminal (WSL if available) and navigate to this directory:
   ```bash
   cd /mnt/c/Users/AK/OneDrive/Desktop/LINEX/git-practice
   ```

2. Initialize a new git repository:
   ```bash
   git init
   ```

3. Create a simple file and track it:
   ```bash
   echo "Hello Git" > hello.txt
   git add hello.txt
   git commit -m "Initial commit with hello.txt"
   ```

4. Explore basic commands:
   - `git status`
   - `git log`
   - `git diff`

5. Create a branch and switch:
   ```bash
   git branch feature
   git checkout feature
   echo "New content" >> hello.txt
   git commit -am "Add new content on feature branch"
   ```

6. Merge back to main:
   ```bash
   git checkout main
   git merge feature
   ```

7. If you have a GitHub account, create a repository and push:
   ```bash
   git remote add origin <your-github-url>
   git push -u origin main
   ```

## Tips

- Use `git help <command>` for detailed documentation.
- Practice undoing changes with `git reset` and `git revert`.

Happy learning! 🚀
