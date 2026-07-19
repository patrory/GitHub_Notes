# Git Working Areas

## Overview

Git manages changes through three primary working areas.

```text
Working Directory -> (git add) -> Staging Area -> (git commit) -> Local Repository
```

## 1. Working Directory
The actual project files you edit. Changes exist only on your filesystem until staged.

## 2. Staging Area (Index)
A temporary area where you prepare changes for the next commit.

```bash
git add main.go
```

Why staging?
- Select only the files you want in a commit.
- Review changes before committing.
- Split unrelated work into separate commits.

## 3. Local Repository
Stores committed snapshots of your project.

```bash
git commit -m "Add greeting"
```

Each commit stores:
- Snapshot of tracked files
- Commit message
- Author
- Timestamp
- Parent commit

## Workflow
1. Edit files (Working Directory)
2. Stage changes (`git add`)
3. Commit (`git commit`)
4. Push (`git push`)

## File Lifecycle
```text
Untracked
  |
git add
  v
Tracked + Staged
  |
git commit
  v
Committed
  |
Modify
  v
Modified
  |
git add
  v
Staged
```

## Useful Commands
| Command | Purpose |
|---|---|
| `git status` | Show current state |
| `git add <file>` | Stage a file |
| `git add .` | Stage all changes |
| `git restore <file>` | Discard unstaged changes |
| `git restore --staged <file>` | Unstage a file |
| `git commit -m "msg"` | Create a commit |
