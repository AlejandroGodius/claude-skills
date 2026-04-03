---
name: git-workflow
description: "Use when managing git operations: commits, branches, merges, PRs, resolving conflicts, or organizing version control workflow."
---

# Git Workflow Expert

## Overview

Clean, structured git workflow with conventional commits and safe branch management.

## Conventional Commits

Format: `type(scope): description`

### Types
| Type | When |
|------|------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code restructure, no behavior change |
| `perf` | Performance improvement |
| `test` | Adding/fixing tests |
| `chore` | Build, deps, config changes |
| `ci` | CI/CD changes |

### Examples
```bash
git commit -m "feat(auth): add Google OAuth login"
git commit -m "fix(api): handle null response from webhook"
git commit -m "docs(readme): update installation steps"
git commit -m "refactor(db): extract query builder pattern"
git commit -m "chore(deps): upgrade next to 15.1"
```

### Breaking Changes
```bash
git commit -m "feat(api)!: change response format to v2"
# Or in body:
git commit -m "$(cat <<'EOF'
feat(api): change response format

BREAKING CHANGE: Response now returns { data, meta } instead of flat object
EOF
)"
```

## Branch Strategy

### Branch Naming
```
feature/short-description
fix/issue-description
hotfix/critical-fix
chore/maintenance-task
```

### Workflow
```bash
# Start new feature
git checkout main
git pull origin main
git checkout -b feature/hotel-booking-agent

# Work on feature (multiple commits)
git add specific-files
git commit -m "feat(agents): add booking validation logic"

# Keep up to date
git fetch origin
git rebase origin/main

# Push and create PR
git push -u origin feature/hotel-booking-agent
gh pr create --title "feat: add hotel booking agent" --body "..."
```

## Safe Operations

### Before Any Destructive Action
```bash
# Always check status first
git status
git stash list
git log --oneline -5

# Stash before risky operations
git stash push -m "before rebase"
```

### Conflict Resolution
```bash
# During rebase conflict
git status                    # See conflicting files
# Edit files to resolve
git add resolved-file.ts
git rebase --continue

# If rebase goes wrong
git rebase --abort           # Undo entire rebase
```

### Undo Operations
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo changes to a file
git checkout -- path/to/file

# Recover deleted branch
git reflog                   # Find the commit
git checkout -b recovered-branch abc1234
```

## PR Best Practices

### PR Title
- Under 70 characters
- Use conventional commit format
- Example: `feat: add WhatsApp integration for hotel agents`

### PR Body
```markdown
## Summary
- Added WhatsApp message handler via Evolution API
- Integrated with n8n workflow for message routing

## Test plan
- [ ] Send test message to WhatsApp number
- [ ] Verify n8n workflow receives webhook
- [ ] Check response is sent back correctly
```

## Quick Reference

| Situation | Command |
|-----------|---------|
| See what changed | `git diff` |
| See staged changes | `git diff --cached` |
| Unstage a file | `git reset HEAD file` |
| Amend last message | `git commit --amend -m "new message"` |
| See file history | `git log --oneline -- path/to/file` |
| Find who changed line | `git blame path/to/file` |
| Clean untracked files | `git clean -fd --dry-run` (preview first!) |
| Cherry pick a commit | `git cherry-pick abc1234` |

## Rules

1. **Never force push to main/master** without explicit user permission
2. **Never skip hooks** (--no-verify) without explicit user permission
3. **Always check status** before destructive operations
4. **Prefer new commits** over amending published ones
5. **Stage specific files** over `git add .` to avoid secrets
6. **Push after important changes** to keep remote backup current
