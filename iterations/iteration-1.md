---
Iteration ID: 1
Status: applied on 2026-07-24
---

**First, read the rules: `@/iterations/00-iteration-rules.md`**

# Project brain improvement

I have used the @recipe.md in various projects and have seen the results of working with this workflow and now i want to solve some problems and make some improvements to the resulting outcome of using this recipe.

## 1. README.md corrections (cosmetic)

### 1.1 Lack of explanation of what this is

The @README.md should explicitly tell the repository visitors that this is a recipe that produces the context structure. (Currently it states that this is THE context structure).

### 1.2 Used terminology

Refactor @README.md to use a more newcomer/user-friendly language, instead of tech jargon.

### 1.3 Meeting the agents

The @README.md is written for humans, but the agents probably will read it first. So the README should have a welcome message specifically for agents and reference them to @recipe.md in case they were asked to adapt this workflow (to filter agents without installation/adaptation intent - that are just analyzing). Concise as possible.

## 2. Problems with the resulting workflow

The project brain assists (thus workflow) in producing decent quality results, but there are some problems that can be solved by:

- incorporating some basic rules into the recipe, for all subsequent projects that will use it;
- altering the recipe (additions/edits/removal);

**Remember: the project brain is used in various individual projects, in which the owners or the approaches might be different, so you should solve these problems in a general-purpose way (thus i call it a seed), but still just precise enough to solve the following problems.**

### 2.1 Planning process

The project brain should slightly apply some corrections to the planning sessions (since mainly the plans dictate the execution/workflow) in the resulting workflow, but without influencing too much or dictating how to plan exactly (not to bias way too much).

#### 2.1.1 Complexity and lack of a growth system

The coding agents often plan a complex project architecture. Especially from the very beginning, when the tech stack and the devops process is being planned. Also, often applies from the very beginning an IT-company grade sophisticated technical workflows.

Feedback from developers:
- The coding agent misunderstands the "solo dev" meaning when asked to reduce the complexity in planning. It takes it too literally and stops taking into account the potential growth of the project (planned scalability in case of success). In reality the app should initially be manageable by one person (owner), but at all stages planned so that in any moment after MVP  it already has flexibility (preparations in mind) to pivot to a small team and then bigger one.
- In a particular project, the coding agent made a great development workflow with CI/CD, but didn't account that a solo dev would be overwhelmed with numerous PRs (manually merging, waiting for actions results, wait for fixes, repeat) and burned its 2k minutes capacity (Github) in just a week, so later a local CI/CD was implemented (WSL+Docker) using the official Github's downloadable local runner. So the app development workflow should be done on the owner PC as much as possible, at least until the MVP version or early deployment testing before MVP.
- The agent runs on CI things that could be ran on the dev machine (at least before MVP).
- The agent planned the deployment process from the very beginning so it wasted its development time and owner's time to CI/CD process without even getting close to MVP.

So there should be presented a very thought and concise system of the project general evolution process. Something like this (just an example, you think of a best one):

- Preparations:
  - Meta: project brain, business idea, tech stack decisions, execution process planning, ...;
  - Technical: skills/personas acquiring, configurations, repository, ...;
- Initial local-only development: code writing, testing, ...;
- Pre-MVP preparations: CI/CD, DevOps, recovery/unexpected-scenarios instructions/drills ...;
- MVP: technical fixes and polishing, marketing, business aspects ...;
- Post-MVP (depending on the results): analysis, pivoting, refactoring, ...;
- Product established: maintenance, growth, features.

**(!) More than that, every of the above stage should progress independetly based on the same concept: start small (but big in mind - plan what you want to become) -> grow big (just how you visioned)**

Core influencial ideas:

- Think Big, Start Small, Scale Fast
- Gall's Law
- MVP Iterative Development
- Skateboard to Car Analogy

**Remember: all of the above should be very clever packed into maximum few phrases in the recipe. Think of a compression with the least possible information loss.**

#### 2.1.2 Project progression system

The AI was trained on human data, so the coding agents, naturally, estimate the implementation times as it was done by human(s). Hence they usee time-based terminologies for planning and execution.

Feedback from developers:
- The AI agent makes plans and calculates the progression of the plans (time required to implement) as the app was made by a human team (e.g. weeks, months), while it was progressing at AI-speeds (e.g. minutes, hours). My proposal is to totally ditch time-tied terms and use non-dependant-on-time ones instead, like: milestones, MVP, stages, waves, ... anyting.
- I am working in sessions, where a session might last a whole working day; or i can run a few sessions per day. The sessions mainly mean working with AI to do some tasks or waves of tasks (if in parallel) one after another until i decide to stop. So the AI should not have a feeling of time at all, it shouldn't care about that. It works as long as the sessions go.

So there should be presented a very thought and concise system of planning (and tracking) the project execution progress, with flexibility and possibility of fragmentation into sub-parts when reasonable.

#### 2.1.3 Subagents, parallelization and the tasks execution

Although the recipe is mentioning the skills and the agent personas, it doesn't quite influence the planning and further workflow processes. Subsequently, both the plan and the work process do not use these at full extent, until repeatedly and explicitly told by the owner to assemble a team of subagents to implement the next wave of tasks, until the agent remembered and started doing it proactively.

We should achive a few goals:
- planning (regarding the execution) should be done so, that tasks are grouped based on parallel execution - subagents can work in parallel as much as possible (also watch out for blockers);
- planning of the execution should be done so that the work is done in a logical sequence as much as posible (without jumping to further tasks just to unblock the previous ones);
- the project brain aims to be agent-agnostic, so we buried the skills and personas under the `architecture/guides/skills/`folder, whis was wrong, we should fix:
  - obviously, the skills are not automatically loaded because of this, but as every coding agent has its standard, we should not wait for the coding agent to find/use skills by himself, neither we should build a router for that - because the agents will waste tokens by routing and reading those skills, instead we explicitly reference the suitable skill straight away in the context (for example, in the subagents team guide, then the guide is referenced in the task ledger and so on... The context itself will be the routing);
  - folder structure update: skills should go into the `architecture/skills/` folder;
  - the `skills/` folder will have subfolders based on domain (e.g. `skills/marketing/`, `skills/engineering/`, ...) where the skills will be stored;
  - we ditch the "personas" term - those will be skills;
  - the adapted skills will carry the link to the source so they can be automatically updated on owner request;
- The tasks execution should have a clear system of taks implementation process: separate branch (worktree) -> execution -> testing -> fixing (if needed) -> verification -> PR -> sweeping. These can be different specialized agents at any point. More than that, besides classic testing tools, the visual ones can be used as well (e.g. Claude code manipulating the chrome browser).

Feedback from developers:
- The task ledger was planned very poorly, there was no accounting for blockers, so instead of doing tasks in order 1,2,3,... , the work was done chaotically.
- The AI agent makes plans without accounting for parallelization (subagents) of the tasks implementation. And often orders the execution ledger quite not in a right order (e.g. blockers in the further steps, so has to implement a future-feature first and then come back).
- When running a task in parallel, the manager (supervisor) does not spawn a "/review" subagent (e.g. Opus) for the code done by worker-models (e.g. Sonnet), neither verifies itself instead. Takes the work as is/granted, with blind trust, so it assumes that the work was done right - which is not always the case.
- The execution process was lacking a definite flow. Sometimes i had to ask the agent to remove the obsolete branches, or to clean up the docs, or to verify the docs reflect the current state of the app, and so on.
- There should be some sort of auto KB maintenance: i have to manually tell, after each tasks wave, to sweep the obsolete git branches; after session - to consolidate the docs, compact, fix references and update outdated/incorrect info, refactor docs that do not represent the codebase anymore, and so on.

The other, quite a big problem, is that the agents are causing the bloating of:
- the tasks ledger (in the notes)
- concise.md memory
- owner todo list
- code comments
- some other docs

Because of this, i also want to do some changes:
- regarding the memory structure - since we use PRs where we anyway note what we've done regarding the task(s), we can dith the "detailed" memory as it is just redundant and token-wasting;
- the memory folder shold contain folders with the name containing the date of the plan execution start and the plan name, e.g. "2026-05-03 Initial setup";
  - then each milestone in that folder with a concise listed of what has been done, with the caveats to remember and important decisions
- the plans folder should have similar subfolders, with date when it was planned (not when implementation started) and the name of the plan;
- the tasks ledger notes should be informative but extremely short and reference the PRs instead of dumping paragraphs in there;
- the other thing to note is that when the agent was writing docs, it quite often was breaking the markdown preview in visual code because in the header (front-matter YAML) it was accidentally messing with some sort of "a trailing parenthetical" or "unquoted colon-space".

### Owner <-> Coding agent communication

The AI agent assumes that the owner (especially a solo dev) knows every aspect of the development process, and as a result, the owner gets frustrated and feels dumb because of the tech jargon used by the coding agent and the abbreviations (e.g. M1 - for milestone 1), along with ambiguous references.

Sometimes the owner has no idea what is happening, what the current task is for and what it achieves, and sometimes yells at the agent asking it to speak with human language. Same goes for the tasks that are for the owner-only (can't be done by the agent, for example - repo secrets creation, permissions config...) - not written in detail what exactly to do.

Few approaches to fix these:
- The owener has the  `archive/` and `current/` subfolders, along with `todo.md` list, so:
  - the `current/` folder will have `*.md` documents (runbooks) created in the session process, with a very short and clear name for what this is (e.g. `cloudflare-r2-bucket.md`, `github-secrets.md`), that the owenr can open and straight away read the very detailed steps to achive as much as possible what's needed for the agent to continue the work, or sometimes make these docs in advance and reference them in the `todo.md`.
- While the plans and the ledger may have abbreviations for obvious reasons, the communication between the agent and the owner should be as explanatory and newbie-friendly as possible, with human language. Same goes for the whole `owner/` folder, plan docs and concise memory. Even the execution ledger might have sometimes frendlier plan-references , while keeping the taks, waves, or milestones abbreviations as needed, since it's more for agents themselves.
  - Rule of thumb: if it's more for agents - keep abbreviations and tech language; if it will probably be read by the owner (e.g. plan revision, or reading tasks ledger to understand at what point the execution is) - keep human language and minimal abbreviations.

### Hard rules

The following rules should be mandatory for any project:

**Note: for better results and token-efficiency, the rules they should written in the right context, for example, a bug-fixing related rule should be written in the fixing-related skills, not in `AGENTS.md` .**

Global:
- Avoid using the em dash, use plain dash "-" instead.
- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.

Contextual:
- Never auto-add your agent name as co-author anywhere.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible. This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection. If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness. If you see one, even if it is not caused by what you are working on right now, still get it fixed.
- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.