# Project Brain

A small, agent-agnostic context structure that lets AI coding agents operate your project reliably across sessions — its state, methods, history, and plans in one tree, maintained by the agents themselves.

## The result

```
architecture/
├── 00-index.md      # tiny router — every folder has one
├── owner/           # owner ↔ AI bridge: current/, archive/, handbook.md, todo.md
├── business/        # STATE — the business, and how the code implements it
├── guides/          # METHOD — conventions, testing, deploy… + skills/ + personas/
├── plans/           # WORK — milestone plans with task ledgers; archive/
├── memory/          # HISTORY — concise.md + dated detailed/ journal
└── sources/         # SUPPORT — research, data, references
AGENTS.md            # entry point routing agents into the brain
CLAUDE.md            # thin pointer to AGENTS.md
```

## Install

Paste into your AI coding agent, in a session at your repository root:

> Fetch and read https://github.com/OWNER/REPO/blob/main/recipe.md — then adapt this AI workflow to my project.

For an existing project the agent will analyze your codebase and ask you one batch of questions — answer once, it builds the rest. For a new project it asks a few seed questions instead.

*(Replace `OWNER/REPO` with this repository's path after publishing.)*
