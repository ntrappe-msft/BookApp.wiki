# Git Cheat Sheet

## Branches

- Create a new branch: `git checkout -b <new branch name>`

## Adding Files

- Add all files: `git add .`
- Add files of a type (e.g., c++): `git add *.cpp`
- Add specific files: `git add <path to file>`
- See which files you've added: `git status`

## Committing Files

- Commit files: `git commit -m <commit message>`
- Undo the latest commit: `git reset --soft HEAD~1`
- List the commit IDs _(first is most recent)_: `git log`
- See which files were just committed: `git show <recent commit ID> --name-only`

## Pushing Files

- Push committed file(s) to a branch: `git push origin <destination branch>`

## Managing Changes

- Reset branch to most recent commit: `git reset --hard HEAD`
- Pull the latest changes: `git pull origin <branch-name>`
- Save your changes: `git stash`