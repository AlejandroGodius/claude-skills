---
name: brain-review
description: Review and clean up memory files, find outdated info, duplicates, and suggest updates
user-invocable: true
allowed-tools: "Read, Glob, Grep, Edit, Write"
---

# Brain Review — Memory Audit

## Steps

### 1. Read all memory files
- Read `~/.claude/CLAUDE.md` (global)
- Read all files in the current project's memory directory
- Read CLAUDE.md from each project root if accessible

### 2. Check for issues
- **Outdated**: Items marked PENDIENTE/TODO older than 2 weeks
- **Duplicated**: Same information in multiple files
- **Contradictions**: Conflicting info between files
- **Stale**: Project statuses that may have changed
- **Bloat**: Files over 200 lines that should be split
- **Missing**: Projects without CLAUDE.md

### 3. Report
For each issue found:
- File and line number
- What's wrong
- Suggested fix

### 4. Ask before fixing
Show the report and ask permission before making any changes.

## Rules
- NEVER delete memory without asking
- NEVER modify credentials sections
- Flag any exposed secrets found in committed files
