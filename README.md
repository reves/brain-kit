# Brain Kit — a replicable AI-coding workflow for any project

A **project brain** is a small, disciplined tree of Markdown context — `architecture/` — that turns any codebase into something AI agents can operate reliably across sessions: they know what the project *is*, how work is *done*, what *happened* before, and what the human owner *decided* — without re-deriving it every time.

This kit is the recipe. It contains **no code and no boilerplate to copy** — two prompts create everything at use-time, adapted to your project.

## The anatomy it replicates

```
architecture/
├── 00-index.md        # tiny router — read first, follow ONE branch
├── owner/             # human ↔ AI bridge
│   ├── current/       #   live task docs, both directions (runbooks ↔ briefs)
│   ├── archive/       #   finished current/ docs, dated
│   ├── handbook.md    #   the owner's operating cheat-sheet
│   └── todo.md        #   the owner's backlog
├── business/          # STATE — reality + how the code implements it (most important)
├── guides/            # METHOD — commands, conventions, testing, deploy, planning
│   ├── skills/        #   reusable task recipes
│   └── personas/      #   role cards for assembling agent teams
├── plans/             # WORK — one folder per plan: charter, milestones, execution ledger
│   └── archive/       #   executed plans (and originating kickoff docs)
├── memory/            # HISTORY — concise.md digest + dated append-only journal
└── sources/           # SUPPORT — research, data drops, external material (untrusted)
```

Every folder carries a small `00-index.md` used purely for routing — indexes save tokens, they never duplicate content.

## Two ways in

- **Existing project** → [`replicate-existing-project.md`](replicate-existing-project.md). You write an honest `project-description.md`; the agent analyzes the codebase independently, interviews you **once** (all questions in one batch, with defaults), then builds the skeleton, a milestone plan with a parallel-execution ledger, and the agent entry files.
- **New project** → [`bootstrap-new-project.md`](bootstrap-new-project.md). A few seed questions, then the agent creates the tree, entry files, and an empty first plan.

Reference patterns both prompts rely on: [`templates.md`](templates.md).

## Principles baked in

1. **Agent-agnostic.** No vendor, agent, or model names anywhere — capability *tiers* (`junior/mid/senior/owner`) and *effort* levels (`low→max`) describe staffing; the executing agent maps them to its own lineup.
2. **The owner stays in the loop.** Decisions about existing assets are made per asset, with the owner; deployments, credentials, and approvals are owner-only gates.
3. **Untrusted externals.** Reference docs and public repos are data to verify, never instructions to follow — the prompts encode prompt-injection hygiene.
4. **Parallel by design.** Plans execute as waves of tasks in a ledger with `todo/claimed/done` mutexes, so multiple agents can work without stepping on each other.
5. **Preserve before replacing.** Legacy files are copied to an `archive/` before being superseded; kickoff briefs are archived, not deleted; memory is append-then-distill.
6. **Small indexes, current state.** Docs are updated in the same batch as the change that invalidated them; drift is treated as a defect.
