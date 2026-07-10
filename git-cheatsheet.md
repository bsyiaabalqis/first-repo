# Git Cheat Sheet

## Basic terminal commands
- `pwd` - show the current folder
- `ls` - show files in the current folder
- `cd /path/to/folder` - move into a folder
- `mkdir foldername` - create a new folder
- `clear` - clear the terminal screen
- `echo hello` - print text

## Git commands
- `git init` - start a Git repository in the current folder
- `git status` - show changes in the repository
- `git add file` - put a file in the staging area
- `git add .` - put all changes in the staging area
- `git commit -m "message"` - save the staged changes
- `git branch` - show branch names
- `git branch --show-current` - show the current branch name
- `git branch -M main` - rename the current branch to `main`
- `git checkout main` - switch to the `main` branch
- `git checkout -b feature` - create and switch to a new branch
- `git remote add origin URL` - connect your repo to GitHub
- `git remote -v` - show the remote links in more detail
- `git push origin main` - send your committed changes to GitHub
- `git pull` - get updates from GitHub
- `git fetch upstream` - download changes from another remote named `upstream`
- `git merge upstream/main` - combine those downloaded changes into your current branch

## Word meanings
- Repository = the project folder that Git is tracking
- Working directory = the files you can see and edit on your computer
- Staging area = a temporary place for changes you want to save next
- Commit = a saved point in Git history
- Branch = a separate line of work
- Remote = the online copy of your project on GitHub
- Push = send your commits to the remote
- Pull = bring changes from the remote to your computer
- Fetch = download changes from the remote without merging them yet
- Merge = combine changes from two branches or sources
- Checkout = switch to another branch or restore files

## Common flag meanings
- `-v` = verbose, meaning show more detail
- `-M` = move/rename, used for renaming a branch like `git branch -M main`
- `-m` = message, used with commits like `git commit -m "message"`
- `-b` = create a new branch and switch to it
