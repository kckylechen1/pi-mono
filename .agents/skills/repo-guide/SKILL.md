---
name: repo-guide
description: Provides an overview of the pi-mono repository structure, packages, and common development commands.
---

# Repo Guide

## Repository Structure

This is a TypeScript monorepo managed with npm workspaces. Key packages:

| Package | Path | Description |
|---------|------|-------------|
| pi-ai | `packages/ai` | Unified multi-provider LLM API |
| pi-agent-core | `packages/agent` | Agent runtime with tool calling |
| pi-coding-agent | `packages/coding-agent` | Interactive coding agent CLI |
| pi-mom | `packages/mom` | Slack bot delegating to pi coding agent |
| pi-tui | `packages/tui` | Terminal UI library |
| pi-web-ui | `packages/web-ui` | Web components for AI chat |
| pi-pods | `packages/pods` | CLI for managing vLLM deployments |

## Common Commands

```bash
npm install          # Install all dependencies
npm run build        # Build all packages
npm run check        # Lint, format, and type check (run after code changes)
```

## Notes

- `npm run check` requires `npm run build` to have been run first.
- Never run `npm run dev`, `npm run build`, or `npm test` from the repo root during normal development.
- Run specific tests from the package root: `npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts`
