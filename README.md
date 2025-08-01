
# Git & GitHub assignment 2

## 1) Fork

A **fork** is a personal copy of someone else's repository on your GitHub account.  
It allows you to make changes without affecting the original project.  
Forking is commonly used in open-source contributions—you fork, make changes, and then create a pull request to suggest those changes.  
The original repo remains untouched unless the owner accepts your pull request.  
Command-line operations aren't required for forking—it’s done via the GitHub interface.

## 2) Cherry Pick

`git cherry-pick` is used to apply a specific commit from one branch into another.  
Instead of merging all changes, it lets you “pick” just one commit and bring it into your current branch.  
This is helpful when you want to apply a bug fix or feature without merging the full branch.  
Command:
```bash
git cherry-pick <commit-hash>
```
You can find the commit hash using `git log`.

## 3) Merge Conflict

A **merge conflict** occurs when Git cannot automatically combine changes from two branches.  
This usually happens when the same line in a file is changed in both branches.  
Git highlights the conflicting section, and you must manually choose which code to keep.  
After resolving, you must stage the file and commit the changes.

Example steps:
```bash
# Resolve the conflict in the file manually
git add <filename>
git commit -m "Resolved merge conflict"
```

## 4) Stash

`git stash` temporarily saves your uncommitted changes so you can work on something else or switch branches without losing progress.  
It clears the working directory while keeping the changes stored in a stack.  
You can later reapply them when needed.

Common commands:
```bash
git stash          # Save changes
git stash list     # View all stashed changes
git stash apply    # Reapply the latest stash
git stash drop     # Delete a specific stash
```

## 5) Tags

**Tags** in Git are used to mark specific points in history, often for releases like `v1.0`, `v2.0`, etc.  
They help identify stable versions of your code and are commonly used in deployments and versioning.  
There are two types: **lightweight** (just a name) and **annotated** (with metadata like message, tagger, and date).

Commands:
```bash
git tag v1.0                     # Create a lightweight tag
git tag -a v1.0 -m "Release 1.0" # Create an annotated tag
git push origin v1.0             # Push a tag to remote
git tag                          # List all tags
```

