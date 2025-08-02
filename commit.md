---
name: commit
description: Analyze changes and create a well-structured commit with conventional commit format
---

# Smart Commit Command

Analyze staged changes and create a conventional commit message.

## Process:
1. **Analyze Changes**: Review `git diff --staged` to understand modifications
2. **Generate Message**: Create conventional commit message
3. **Execute Commit**: Run `git commit` with generated message

## Analysis Steps:

### Get Changes
```bash
# Check staged changes, fallback to unstaged if nothing staged
STAGED=$(git diff --staged --name-status)
if [[ -z "$STAGED" ]]; then
    UNSTAGED=$(git diff --name-status)
    [[ -n "$UNSTAGED" ]] && git add .
fi
Analyze File Changes
bashCHANGES=$(git diff --staged --name-status)
DIFF=$(git diff --staged)
Generate Commit Message
Format: <type>[scope]: <description>
Types:

feat: New feature
fix: Bug fix
refactor: Code refactoring
docs: Documentation
style: Code style/formatting
test: Tests
chore: Maintenance

Smart Detection:
bash# Detect type from changes
TYPE=""
[[ "$CHANGES" =~ \.md$|docs/ ]] && TYPE="docs"
[[ "$CHANGES" =~ test|spec ]] && TYPE="test"
[[ "$DIFF" =~ TODO|FIXME|bug|error ]] && TYPE="fix"
[[ "$CHANGES" =~ package\.json|requirements\.txt ]] && TYPE="chore"
# Default to feat for new functionality, refactor for modifications
Scope Detection:

Extract from file paths (e.g., src/auth/ → auth)
Common scopes: api, ui, auth, db, config

Description Generation:

Analyze actual code changes in diff
Use imperative mood ("add", "fix", "update")
Keep under 50 characters
Be specific about what changed

Examples:
bashfeat(auth): add JWT token validation
fix(api): resolve null pointer in user service  
refactor(ui): simplify component structure
docs: update API documentation
test(auth): add login flow tests
chore(deps): update React to v18
Execute Commit
bashgit commit -m "$COMMIT_MESSAGE"
Key Intelligence:

Change Analysis: Parse diff content to understand intent
Pattern Recognition: Detect commit type from file patterns and code changes
Scope Extraction: Identify logical scope from file paths
Conventional Format: Ensure consistent, readable commit messages
Imperative Mood: Generate proper commit message style