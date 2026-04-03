---
name: deploy
description: Deploy current project to Vercel production and verify
argument-hint: "[project-name]"
user-invocable: true
allowed-tools: "Bash, Read, Glob, Grep, WebFetch"
---

# Deploy to Production

## Steps
1. Run `npm run build` to verify build succeeds locally
2. Run `vercel --prod` to deploy
3. Wait for deploy URL
4. Check the live URL responds with 200
5. Report: deploy URL, build time, any warnings

## Rules
- NEVER deploy if build fails locally
- NEVER deploy with uncommitted changes without asking first
- Always show the production URL at the end
- If there are TypeScript errors, fix them first
