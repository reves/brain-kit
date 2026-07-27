---
Iteration ID: 2
Status: applied on 2026-07-27
---

**First, read the rules: `@/iterations/00-iteration-rules.md`**

# Parallelized workflow improvements

Recently I have used the @recipe.md in a complex project, where AI development paralleization is heavily used, and I noticed some critical problems with the parallelization, especially with the builder-type subagents.

Since the parallelization bacame the default method of development with AI, some improvements are needed to the resulting outcome of using this recipe.

## 1. Development resources

### 1.1 Resources distribution

Naturally, i am used to work sequentially, so even when i was developing with AI, i had the same mindset for the developing process: a shared docker container running in the background for the backend dev, a node.js server running in console for the frontend dev, so a single shared port for the subagents, and so on.

With parallelization, the problem became very clear, the agents need to run their own containers, servers, ports - whenever sharing of resources becomes a problem (race condition), like data corruption, confusion, miscommunication.

**Note: resources distribution should be done in a balanced and robust manner - when the count of working agents increases, the PC resources utilization also increases. So for a bigger number of agents, a resources claiming system (mutex) is required to avoid race condition / collision.**

Developer feedback:
> Subagents are working with the same dev environment, same ports (local dev address), so they mess with each other (for example, one agent nukes the database after its work is done, while the other subagent was just trying to test something at same exact moment and was confused why nothing works).

### 1.2 Responsibility and cleanup

Each agent should be responsible of the mess it creates during its task development run. The "workplace" should remain clean after its work is done:

- Resources should be released
- Artifacts should be cleared

Developer feedback:
>> Some subagents leave zombie containers or dev servers running after they finished the testing.

## 2. Area of responsibility

Parallelization is not just about workers, but also about the orchestrator (supervisor agent), and their work together as a team towards the same main goal. However, it should be very clear who does what.

An example: it happens that the builder agents are writing to the docs on their branch (worktree) and then open a PR with the work done and the docs changed. Meanwhile, in the project, the docs are going straight to the main branch (without CI/CD trigger) so the task-claiming or resource-claiming is visible to everyone in real time.

Maybe some sort of hierarcy would be more efficient, like: subagent <-> orchestrator communication allows the orchestrator to understand what's going on and write the docs itself, while the subagents don't touch the docs at all.

Developer feedback:
> When subagents do their work, each of them creates a PR when finishes. And when i merge a PR, the subsequent ones (to be merged) start suddenly showing merge conflict - obviously, because of the PR that i just merged. This is mainly concerning docs (memory, business, ledger,...), as the code is rarely conflicting thanks to how orchestrator sets the boundaries to each subagent. So some sort of discipline or system should be in place to avoid wasting time and resources for resolving conflicts on every PR because of the previous one merged.

## How the orchestrator agent reports to the owner

It is obvious that this type of work organization is replicating the human teams organization. So the same principles apply. And one of the most noticeable missing principle is not to flood the owner with overkill detailed messages.

Developer feedback:
> The main agent explains in details every code change and what the problem was and what he or the subagent did - which is overwhelming when running multiple agents in parallel which develop very fast, so the owner gets too detailed reports which would be fine for a very small project but it's too unnecessary for bigger projects. If something is detailed but it's worth telling the owner - totally acceptable, but constantly telling all the details is counterproductive (wasting owner's read time and wsting model's tokens for writing all that).