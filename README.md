# Brain Kit - Your Project's Brain

A small, agent-agnostic context structure that lets AI coding agents operate your project reliably across sessions - its state, methods, history, and plans in one tree, maintained by the agents themselves.

## The result

```
[...]                #your project files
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

```
Adapt the following AI workflow to my project: <THIS_REPOSITORY_URL>
```

For an existing project the agent will analyze your codebase and ask you one batch of questions - answer once, it builds the rest. For a new project it asks a few seed questions instead.
