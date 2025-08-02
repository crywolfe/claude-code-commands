---
name: create-pr
description: Create a GitHub Pull Request with intelligent analysis using gh CLI
---

# Create GitHub Pull Request

Analyze current branch changes and create a GitHub PR with intelligent title and description.

## Process:
1. **Analyze Changes**: Compare current branch with main/master
2. **Generate Content**: Create PR title and description from changes
3. **Create PR**: Use `gh pr create` with generated content

## Analysis Steps:

### Get Branch Info
```bash
CURRENT_BRANCH=$(git branch --show-current)
BASE_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@')