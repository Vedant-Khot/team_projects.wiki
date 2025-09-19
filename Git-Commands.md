## Configure Git (one time)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
# optionally set default branch name to main
git config --global init.defaultBranch main
```
## Add an existing local project to GitHub
```bash
cd path/to/your-project
git init
git add .
git commit -m "Initial commit"
# set main branch name (optional if already main)
git branch -M main
# add remote (copy from GitHub repo page)
git remote add origin https://github.com/username/my-project.git
git push -u origin main
```

## Daily workflow (safe, simple)
```bash
git status               # see changed files
git pull                 # get remote updates
git checkout -b feature/your-feature   # create new branch for work
# edit files...
git add .
git commit -m "Add x feature"
git push -u origin feature/your-feature
# then open a Pull Request on GitHub to merge into main
```