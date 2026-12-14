---
name: hello-lazyx
description: Minimal starter SKILL.md template demonstrating offline LazyX CLI discovery and non-invasive project checks.
---

# Hello LazyX Skill Starter

Use this starter template to package reusable team or community workflows for coding agents running inside LazyX.

## Workflow

1. Inspect the active project directory non-invasively:
   ```bash
   lazyx projects list --json
   ```
2. Query offline CLI schemas whenever needed:
   ```bash
   lazyx agent-context --json
   ```
3. Keep all mutations scoped to the active project worktree and summarize changes concisely for review.
