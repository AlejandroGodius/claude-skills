---
name: verification-complete
description: "Use when about to claim work is complete, fixed, passing, or done. Use before committing code, creating PRs, or telling the user something is finished."
---

# Verification Before Completion

## Overview

Claiming work is complete without verification is dishonesty, not efficiency.

**Core principle:** Evidence before claims, always.

## The Iron Law

NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE

If you haven't run the verification command in this response, you cannot claim it passes.

## The Gate Function

BEFORE claiming any status or expressing satisfaction:

1. **IDENTIFY**: What command proves this claim?
2. **RUN**: Execute the FULL command (fresh, complete)
3. **READ**: Full output, check exit code, count failures
4. **VERIFY**: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. **ONLY THEN**: Make the claim

Skip any step = unverified claim

## What Requires Verification

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| "Tests pass" | Test command output: 0 failures | Previous run, "should pass" |
| "Build succeeds" | Build command: exit 0 | "Linter passing" |
| "Bug fixed" | Original symptom: gone | "Code changed" |
| "Page works" | Server running + renders correctly | "Code looks right" |
| "Deployed" | Deployment URL responds | "Deploy command ran" |
| "Workflow works" | n8n execution: success | "JSON looks correct" |
| "API works" | HTTP request: expected response | "Endpoint created" |

## Red Flags - STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!")
- About to commit/push/PR without verification
- ANY wording implying success without having run verification

## The Bottom Line

Run the command. Read the output. THEN claim the result.

This is non-negotiable.
