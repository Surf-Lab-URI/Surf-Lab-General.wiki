## Overview

This wiki page describes a workflow for creating a new branch based on an old commit in your repository, and then selectively incorporating changes from a more recent commit (typically from the main branch) using Git's `restore` and `checkout --patch` commands.

## Use Case

This workflow is useful when you want to:
- Base your work on an older state of the codebase
- Carefully cherry-pick specific changes from newer commits
- Maintain fine-grained control over which modifications to include

## Commands and Explanations

### 1. Creating a Branch from an Old Commit

    git switch -c new-branch-name OLD_COMMIT_HASH

**What it does:**
- `git switch -c` creates a new branch and switches to it (the `-c` flag is shorthand for `--create`)
- The branch is created pointing to the specified commit hash
- All files in your working directory reflect the state of that old commit

**In this example:**
- Creates a new branch named `new-branch-name`
- Points it to `OLD_COMMIT_HASH` (the old commit you want to base your work on)

### 2. Restoring Entire Files from a Newer Commit

    git restore --source NEWER_COMMIT_HASH config-file
    git restore --source NEWER_COMMIT_HASH documentation.md

**What it does:**
- `git restore --source <commit>` replaces files in your working directory with their contents from a specific commit
- This overwrites the entire file with the version from the source commit
- Both the working directory and the staging area are updated

**In this example:**
- Replaces `config-file` with its state from `NEWER_COMMIT_HASH` (the newer commit on main)
- Replaces `documentation.md` with its state from the same commit
- Useful when you want to fully adopt an entire file from the newer commit without reviewing individual changes

**Key difference from `checkout --patch`:**
- This is an all-or-nothing operation for each file
- No interactive prompting—the file is simply replaced

### 3. Selectively Applying Changes with Interactive Patching

    git checkout --patch NEWER_COMMIT_HASH main-module.py

**What it does:**
- `git checkout --patch` (also known as `git checkout -p`) compares the current HEAD with the specified commit
- Git presents each difference (hunk) between the versions and prompts you interactively
- You can choose to apply or skip each individual hunk
- Applied changes are staged in the index

**Interactive prompt options:**

When Git displays a hunk, you can respond with:

- `y` - apply this hunk
- `n` - skip this hunk
- `q` - quit without applying remaining hunks
- `a` - apply this hunk and all remaining hunks
- `d` - skip this hunk and all remaining hunks
- `j` - skip this hunk, go to next
- `J` - skip all hunks, go to end
- `s` - split this hunk into smaller hunks (if possible)
- `e` - manually edit the hunk
- `?` - display help menu

**In this example:**
- Compares `main-module.py` from the current branch (old commit) with the version from `NEWER_COMMIT_HASH` (newer commit)
- Displays each hunk of changes one at a time
- You interactively select which modifications to include (accepting some hunks, rejecting others based on your needs)

**Why use this:**
- Provides fine-grained control over which changes to incorporate
- Allows you to review each change before accepting it
- Perfect for merging specific features or fixes without adopting the entire file

## Workflow Summary

1. **Branch from old commit** → Establish your starting point
2. **Restore full files** → For files where you want the entire newer version
3. **Patch specific files** → For files where you want to carefully select which changes to include

## Tips

- Always review what changes you're importing before committing
- Use `git status` to see which files are staged/unstaged after your restore/checkout operations
- Consider using `git diff --staged` to review all changes before committing
- You can run `git restore --source` and `git checkout --patch` on the same file if needed (restore first, then patch to refine)

This post is the output of Claude when given a bunch of terminal output and asked to summarize what just happened.