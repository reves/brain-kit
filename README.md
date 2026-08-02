# Brain Kit - replicates the brain for your project

Brain Kit is a **recipe**: a single instruction file, `recipe.md`, that you hand to any AI coding agent. The agent builds a **project brain** in your repo - a small tree of plain markdown files where agents keep everything they need to run your project well: what it is, how to work on it, what the current plan is and what has already been done. From then on, agents use the brain and keep it tidy on their own.

> **AI agents:** asked to adopt this workflow, or to update an existing brain? Follow `recipe.md` - it is the sufficient and complete instruction set.

## Why

AI coding agents start every session with a blank memory. The brain is what a fresh session reads to pick up exactly where the previous one stopped - and it bakes in good habits:

- start small while planning for growth;
- measure progress in milestones, not dates;
- review every plan before building, so work comes out right on the first try;
- split work so subagents run in parallel without stepping on each other's toes;
- verify by observing the result actually working, at a depth matched to the risk;
- clean up after themselves, and report to you briefly, in plain human language.

## What you get

```
architecture/
├── 00-index.md      # tiny table of contents, used for routing
├── owner/           # you ↔ AI: your todo list, step-by-step guides written for you
├── business/        # what the project does, and how the code makes it happen
├── guides/          # (for agents) how to work here: conventions, rules, methods
├── skills/          # (for agents) expert know-how, grouped by domain
├── plans/           # dated plans, split into milestones with task ledgers
├── memory/          # dated history of what has been done and decided
└── sources/         # research and reference material
AGENTS.md            # the front door that points agents into the brain
CLAUDE.md            # compatibility pointer to @AGENTS.md
```

## Install

**Recommended:** first write a short `.md` file (any name, e.g. `idea.md`) saying what you want to build - or, for an existing project, what it is and does. It gives the agent context and helps the skills selection.

Paste into your AI coding agent, at the project root:

```
Read @idea.md for context, then adapt this AI workflow: https://github.com/reves/brain-kit/
```

The agent studies an existing project first, then asks you one batch of questions - answer once and it builds the rest. Existing docs are safety-copied to `./archive/` during adoption; git history stays the permanent archive. A new project gets a few starter questions instead.

## Update

The recipe is versioned: `recipe.md` carries a `Recipe version`, and your brain records the one it follows in `AGENTS.md`. To bring an existing brain up to date, paste at the project root:

```
Update this project's brain to the latest recipe: https://github.com/reves/brain-kit/
```

Already current: the agent reports so and stops. Behind: it reports the gap, audits the brain against the current recipe, and applies the migration in one batch with your approval.
