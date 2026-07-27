# Brain Kit - replicates the brain for your project

Brain Kit is a **recipe** that creates a **project brain** in the root folder of your project. The kit is just an instruction file - `recipe.md` that you hand to an AI coding agent.

Your agent then builds a **project brain** inside your project - a small tree of folders and plain markdown files, where agents keep everything they need to run your project well: what the project is, how to work on it, what the current plan is and what has already been done.

It works with any AI coding agent: the agents build the **brain**, use it, and keep it tidy on their own.

> **AI agents:** if you were asked to adapt this workflow into a project, just follow `recipe.md` which is the sufficient and complete instruction set.

## Why

AI coding agents start every session with a blank memory. The **brain** is what a fresh session reads to pick up exactly where the previous one stopped - and it bakes in some good habits:
- start small while planning for growth;
- measure progress in milestones instead of dates;
- split work so subagents run in parallel without stepping on each other's toes;
- verify each other's work before merging;
- clean up after themselves, and report to you briefly, in plain human language.

## What the recipe produces

```
architecture/
├── 00-index.md      # tiny table of contents (every folder has one)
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

**Recommended:** first create a single `.md` file in your project (any name, e.g. `idea.md`) explaining briefly the idea you want to build - this helps with the skills selection. For an existing project, explain what it is and what it does, so the agent will have a better context while building the brain.

Paste this into your AI coding agent, in a session at your project root:

```
Read @idea.md for context, then adapt this AI workflow: https://github.com/reves/brain-kit/
```

**Note:** For an existing project, the agent studies your project first and then asks you one batch of questions: answer once and it builds the rest. **Any existing docs are first copied** into an `./archive/` folder, so nothing is lost. For a new project, it may ask a few starter questions instead.
