# Command Reference

## Overview

This document provides a comprehensive reference for all commands and scripts used in the **awesome-journalism** project, including usage examples, options, and best practices.

## Table of Contents

- [Link Validation](#link-validation)
- [Git Commands](#git-commands)
- [GitHub CLI](#github-cli)
- [Editor Configuration](#editor-configuration)
- [Automation Scripts](#automation-scripts)

---

## Link Validation

### check_readme_links.py

**Purpose:** Validate all external links in markdown files to ensure resources remain accessible.

#### Basic Usage

```bash
# Check default file (README.md)
python check_readme_links.py

# Check specific file
python check_readme_links.py README.md

# Check file in different directory
python check_readme_links.py docs/resources.md
```

#### Advanced Usage

```bash
# Custom timeout (30 seconds)
python check_readme_links.py --timeout 30

# Help information
python check_readme_links.py --help

# Run with Python 3 explicitly
python3 check_readme_links.py README.md
```

#### Output Examples

**Successful Check:**
```
Found 46 links to check

[1/46] ✓ 200 https://www.propublica.org/
[2/46] ✓ 200 https://www.poynter.org/
[3/46] ✓ 200 https://cpj.org/
...
[46/46] ✓ 200 https://github.com/topics/journalism

Results: 46 passed, 0 failed
```

**Failed Links:**
```
Found 46 links to check

[1/46] ✓ 200 https://www.propublica.org/
[2/46] ✗ 404 https://example.com/broken-link
[3/46] ✗ TIMEOUT https://slow-site.com/
[4/46] ✗ CONNECTION ERROR https://offline-site.com/
...

Results: 43 passed, 3 failed
```

#### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | All links valid |
| 1 | One or more links failed |
| -1 | File not found or script error |

#### Common Issues

**Issue: ModuleNotFoundError**
```bash
# Error
ModuleNotFoundError: No module named 'requests'

# Solution
pip install requests
# or
pip3 install requests
```

**Issue: Permission Denied**
```bash
# Error
PermissionError: [Errno 13] Permission denied

# Solution (make executable)
chmod +x check_readme_links.py

# Then run
./check_readme_links.py
```

**Issue: False Positives**
```
Some websites block HEAD requests, causing false 403/405 errors
```

#### Installation

**Standard Installation:**
```bash
# Install Python 3 (if needed)
# Ubuntu/Debian
sudo apt-get install python3

# macOS (using Homebrew)
brew install python3

# Windows
# Download from https://python.org

# Install requests library
pip install requests
```

**Virtual Environment (Recommended):**
```bash
# Create virtual environment
python3 -m venv venv

# Activate
# Linux/macOS
source venv/bin/activate
# Windows
venv\Scripts\activate

# Install dependencies
pip install requests
```

---

## Git Commands

### Repository Setup

#### Clone Repository

```bash
# Clone via HTTPS
git clone https://github.com/siddeyg/awesome-journalism.git

# Clone via SSH
git clone git@github.com:siddeyg/awesome-journalism.git

# Clone to specific directory
git clone https://github.com/siddeyg/awesome-journalism.git my-fork
```

#### Fork Workflow

```bash
# Fork on GitHub (via web interface)
# Then clone your fork
git clone https://github.com/YOUR-USERNAME/awesome-journalism.git

# Add upstream remote
cd awesome-journalism
git remote add upstream https://github.com/siddeyg/awesome-journalism.git

# Verify remotes
git remote -v
```

### Branch Management

#### Create and Switch Branches

```bash
# Create new branch
git branch add-new-resources

# Switch to branch
git checkout add-new-resources

# Create and switch in one command
git checkout -b add-new-resources

# Modern alternative (Git 2.23+)
git switch -c add-new-resources
```

#### List Branches

```bash
# List local branches
git branch

# List all branches (including remote)
git branch -a

# List with last commit
git branch -v
```

#### Delete Branches

```bash
# Delete local branch (safe)
git branch -d add-new-resources

# Force delete (discard changes)
git branch -D add-new-resources

# Delete remote branch
git push origin --delete add-new-resources
```

### Making Changes

#### Check Status

```bash
# Full status
git status

# Short format
git status -s

# Show branch and tracking info
git status -sb
```

#### View Differences

```bash
# View unstaged changes
git diff

# View staged changes
git diff --cached

# View changes in specific file
git diff README.md

# Compare branches
git diff main..add-new-resources
```

#### Stage Changes

```bash
# Stage specific file
git add README.md

# Stage all changes
git add .

# Stage all markdown files
git add *.md

# Interactive staging
git add -i

# Stage parts of files
git add -p README.md
```

#### Commit Changes

```bash
# Commit with inline message
git commit -m "Add investigative journalism resources"

# Commit with detailed message
git commit -m "Add investigative journalism resources" -m "- Added ProPublica
- Added The Intercept
- Added Bellingcat"

# Commit all tracked changes
git commit -am "Update resource descriptions"

# Amend last commit
git commit --amend

# Amend without changing message
git commit --amend --no-edit
```

### Syncing Changes

#### Push Changes

```bash
# Push to origin
git push

# Push and set upstream
git push -u origin add-new-resources

# Push specific branch
git push origin main

# Force push (use with caution!)
git push --force
```

#### Pull Changes

```bash
# Pull from current branch's upstream
git pull

# Pull from specific remote/branch
git pull origin main

# Pull with rebase
git pull --rebase

# Fetch without merging
git fetch origin
```

#### Sync Fork

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream main into your main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### History and Logs

#### View History

```bash
# Standard log
git log

# One line per commit
git log --oneline

# Show last 5 commits
git log -5

# Show changes
git log -p

# Graphical representation
git log --graph --oneline --all

# Pretty format
git log --pretty=format:"%h - %an, %ar : %s"
```

#### View Specific Commit

```bash
# Show commit details
git show COMMIT_HASH

# Show specific file in commit
git show COMMIT_HASH:README.md
```

### Undo Changes

#### Unstage Files

```bash
# Unstage specific file
git reset HEAD README.md

# Unstage all files
git reset HEAD

# Modern alternative (Git 2.23+)
git restore --staged README.md
```

#### Discard Changes

```bash
# Discard changes in specific file
git checkout -- README.md

# Discard all changes
git checkout -- .

# Modern alternative (Git 2.23+)
git restore README.md
```

#### Revert Commits

```bash
# Revert specific commit (creates new commit)
git revert COMMIT_HASH

# Revert without committing
git revert -n COMMIT_HASH

# Revert merge commit
git revert -m 1 MERGE_COMMIT_HASH
```

---

## GitHub CLI

### Installation

```bash
# macOS
brew install gh

# Ubuntu/Debian
sudo apt install gh

# Windows (via scoop)
scoop install gh

# Authenticate
gh auth login
```

### Pull Requests

#### Create PR

```bash
# Interactive PR creation
gh pr create

# With title and body
gh pr create --title "Add new resources" --body "Added 5 investigative journalism sites"

# To specific branch
gh pr create --base main --head add-new-resources

# Draft PR
gh pr create --draft
```

#### List PRs

```bash
# List open PRs
gh pr list

# List all PRs
gh pr list --state all

# List your PRs
gh pr list --author @me

# Detailed view
gh pr list --json number,title,author
```

#### View PR

```bash
# View PR in browser
gh pr view 123 --web

# View in terminal
gh pr view 123

# View diff
gh pr diff 123
```

#### Review PR

```bash
# Check out PR locally
gh pr checkout 123

# Approve PR
gh pr review 123 --approve

# Request changes
gh pr review 123 --request-changes --body "Please fix typos"

# Comment on PR
gh pr comment 123 --body "Looks great!"
```

#### Merge PR

```bash
# Merge PR
gh pr merge 123

# Merge and delete branch
gh pr merge 123 --delete-branch

# Squash merge
gh pr merge 123 --squash

# Rebase merge
gh pr merge 123 --rebase
```

### Issues

#### Create Issue

```bash
# Interactive
gh issue create

# With title and body
gh issue create --title "Broken link in README" --body "Link to XYZ returns 404"

# With labels
gh issue create --title "Add new category" --label enhancement
```

#### List Issues

```bash
# Open issues
gh issue list

# All issues
gh issue list --state all

# Filter by label
gh issue list --label bug
```

#### Close Issue

```bash
# Close issue
gh issue close 42

# Close with comment
gh issue close 42 --comment "Fixed in PR #43"
```

---

## Editor Configuration

### EditorConfig

**Supported Editors:** VS Code, Sublime Text, Atom, IntelliJ IDEA, Vim, Emacs

#### VS Code

```bash
# Install extension
code --install-extension EditorConfig.EditorConfig

# Settings are applied automatically
```

#### Vim

```bash
# Install plugin (using vim-plug)
# Add to .vimrc
Plug 'editorconfig/editorconfig-vim'

# Install
:PlugInstall
```

#### Sublime Text

```bash
# Install Package Control
# Then install EditorConfig package
# Preferences > Package Control > Install Package > EditorConfig
```

### Markdown Linting

#### markdownlint-cli

```bash
# Install
npm install -g markdownlint-cli

# Check file
markdownlint README.md

# Check all markdown files
markdownlint '**/*.md'

# Fix automatically
markdownlint --fix README.md

# Custom config
markdownlint -c .markdownlint.json README.md
```

**Example .markdownlint.json:**
```json
{
  "default": true,
  "MD013": false,
  "MD033": false,
  "MD041": false
}
```

---

## Automation Scripts

### GitHub Actions (Proposed)

#### Link Checking Workflow

**File:** `.github/workflows/link-check.yml`

```yaml
name: Check Links

on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday
  pull_request:
  workflow_dispatch:  # Manual trigger

jobs:
  check-links:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: pip install requests

      - name: Check links
        run: python check_readme_links.py README.md

      - name: Comment on PR
        if: failure() && github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '❌ Link check failed. Please verify all links are working.'
            })
```

**Trigger manually:**
```bash
gh workflow run link-check.yml
```

**View workflow runs:**
```bash
gh run list --workflow=link-check.yml
```

#### Markdown Linting Workflow

**File:** `.github/workflows/markdown-lint.yml`

```yaml
name: Lint Markdown

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Lint markdown
        uses: nosborn/github-action-markdown-cli@v3
        with:
          files: .
          config_file: .markdownlint.json
```

### Bash Scripts

#### Batch Add Resources

```bash
#!/bin/bash
# add-resources.sh - Helper script to add multiple resources

FILE="README.md"
CATEGORY="$1"
shift

if [ -z "$CATEGORY" ]; then
    echo "Usage: $0 <category> <name:url:description> ..."
    exit 1
fi

for resource in "$@"; do
    IFS=':' read -r name url description <<< "$resource"
    echo "- [$name]($url) - $description" >> "$FILE"
done

echo "Added $# resources to $CATEGORY"
```

**Usage:**
```bash
chmod +x add-resources.sh

./add-resources.sh "Investigative Journalism" \
    "ProPublica:https://propublica.org:Award-winning investigative journalism" \
    "Bellingcat:https://bellingcat.com:Open source investigation toolkit"
```

#### Validate All Markdown

```bash
#!/bin/bash
# validate-all.sh - Validate all markdown files

find . -name "*.md" -not -path "./node_modules/*" | while read file; do
    echo "Checking $file..."
    python check_readme_links.py "$file"
done
```

**Usage:**
```bash
chmod +x validate-all.sh
./validate-all.sh
```

---

## Quick Reference

### Common Workflows

#### Add New Resource

```bash
# 1. Create branch
git checkout -b add-resource-name

# 2. Edit README.md
vim README.md

# 3. Validate links
python check_readme_links.py

# 4. Commit
git add README.md
git commit -m "Add [Resource Name] to [Category]"

# 5. Push
git push -u origin add-resource-name

# 6. Create PR
gh pr create --title "Add [Resource Name]" --body "Added valuable resource for [purpose]"
```

#### Fix Broken Link

```bash
# 1. Identify broken link
python check_readme_links.py

# 2. Create branch
git checkout -b fix-broken-link

# 3. Update link
vim README.md

# 4. Verify fix
python check_readme_links.py

# 5. Commit and push
git add README.md
git commit -m "Fix broken link to [Resource]"
git push -u origin fix-broken-link

# 6. Create PR
gh pr create --title "Fix broken link" --body "Updated link to [Resource]"
```

### Keyboard Shortcuts

#### Git Aliases

Add to `~/.gitconfig`:

```ini
[alias]
    st = status -sb
    co = checkout
    br = branch
    ci = commit
    ca = commit -a
    cm = commit -m
    cam = commit -am
    unstage = reset HEAD --
    last = log -1 HEAD
    lg = log --graph --oneline --all
```

**Usage:**
```bash
git st       # instead of git status -sb
git co main  # instead of git checkout main
git cm "msg" # instead of git commit -m "msg"
```

---

**Last Updated:** November 16, 2025
**Maintainer:** Documentation Team
