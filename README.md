# Git Cheatsheet

## Where am I?
```bash
pwd                        # show current directory
ls                          # list files/folders here
git rev-parse --show-toplevel   # show repo root path
```

## Create a folder + file
```bash
mkdir myfolder                        # create folder
mkdir -p myfolder/subfolder           # create nested folders (no error if exists)

touch myfolder/filename.txt           # create empty file
echo "some content" > myfolder/file.txt   # create file with content
```

## Check status
```bash
git status                  # see staged / unstaged / untracked changes
git log                     # see commit history
git log --oneline           # compact commit history
```

## Save changes (add → commit → push)
```bash
git add filename.txt        # stage a specific file
git add .                   # stage everything

git commit -m "Message describing the change"

git push                    # push to remote
git push -u origin branch-name   # first push of a new branch
```

## Delete files/folders
```bash
rm filename.txt             # delete untracked file (filesystem only)

git rm filename.txt         # delete tracked file + stage the deletion
git rm -r myfolder          # delete tracked folder + contents

# then commit the deletion:
git commit -m "Remove filename.txt"
git push
```

## Empty folders
Git does NOT track empty folders. Add a placeholder file to keep one:
```bash
mkdir myfolder
touch myfolder/.gitkeep
git add myfolder/.gitkeep
git commit -m "Add empty myfolder with .gitkeep"
```

## Branches
```bash
git branch                       # list branches
git branch new-branch            # create new branch
git checkout new-branch          # switch to branch
git checkout -b new-branch       # create + switch in one step
git merge branch-name            # merge branch into current one
```

## Undo / fix mistakes
```bash
git restore filename.txt         # discard unstaged changes to a file
git reset filename.txt           # unstage a file (keep changes)
git commit --amend -m "New message"   # edit the last commit message
```

## Clone / pull
```bash
git clone <repo-url>        # copy a remote repo locally
git pull                    # fetch + merge latest changes from remote
```

## Quick aliases (optional, add to ~/.zshrc)
```bash
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
```
Then run `source ~/.zshrc` to activate them.