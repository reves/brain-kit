---
Iteration ID: 3
Status: applied on 2026-08-02
---

**First, read the rules: `@/iterations/00-iteration-rules.md`**

# Efficiency-first workflow improvements

I have used the latest revision of @recipe.md in a real project with heavy parallelization and collected findings as I worked. This iteration consolidates my own observations, plus structured feedback I requested from the project's main coding agent (I asked it three things: how it would improve the brain, how efficiently the skills are being used, and where the evolved practice diverged from the recipe). Agent suggestions that contradicted my own findings were discarded (listed at the end of this document).

How, after the previous iteration #2, the workflow went overall:

- The good: the workflow felt more professional and delivered genuinely better results, so the revision #2 was worth it. The tasks parallelization was the biggest win. The product quality improved.
- The regression: the development was quite heavy in tests, like really heavy. The quality improved, but the development time increased by an order of magnitude and the token burn increased drastically. Part of that was my own mistake: I chose "high" effort for the subagents where "medium" was the right choice (verification is correctly kept at "high").

**The main priority of this revision: efficiency.** Anything to minimize the bugs which cause multiple rework rounds, anything to improve the development quality, anything to improve the verification quality, anything to minimize the NEED for verification. One hard boundary: do not cheat for the sake of token saving - the count of do->verify runs specifically must not be sacrificed, it should be the natural outcome. Improve the methodology instead, which will have fewer runs as its effect.

**Remember: as before, solve everything below in a general-purpose way - the recipe stays a seed for many different projects and owners.**

**Update (2026-08-02):** I have settled every open question below in a solution session. The **Solution** blocks and in-place decision notes are final - the apply session implements them as written. Where a solution overrules a field suggestion quoted near it, the overruling is deliberate.

## 1. The core problem - requires solution thinking first: code is not right on the first turn

This one must not be just noted into the recipe - think the solution through first.

The develop -> verify -> fix -> verify... loop works and usually takes no more than 3 turns. The loop itself is not the problem - it is great that these loops exist. The problem is that the initial turn (and the follow-up ones) is not robust: ideally, the code should be written well from the first turn. In practice it feels like 95% of tasks went through all 3 turns and it seems bugs were still left even then, and since we needed to move further, turns 4, 5, 6... could not be afforded. We need to solve the root problem - maybe the planning methodology is lacking something? What is the root cause? Candidate directions (not a closed list):

- Scoping tasks smaller?
- Applying verification turns to the planning process as well?
- Foreseeing edge cases for plan hardening?
- Preplanning and more detailed planning (a plan for building a plan first)? Or just a thought-through and robust planning methodology?
- Other solutions?

The mechanisms in sections 2 and 3 came out of the same project and are candidate ingredients, but the root-cause analysis is still on you.

### Solution: root cause and fix

**The root cause.** Defects enter at three points - the plan (missing acceptance criteria, unstated edge cases, undefined interfaces between tasks), the dispatch (improvised, drifting constraints) and the author's own turn (tests that cannot fail, behaviour never observed) - but they are all detected at the farthest and most expensive point: post-build review, where every discovery costs a full round. A worker's turn today ends at a claim ("code written, tests green"); correctness is only established two hops later. The loop count is a symptom of that feedback distance. Sections 2 and 3 already seal the dispatch and author injection points (composable blocks, defect register, self-checkable definition of done, observation standard); what is missing is the plan side, plus the rule that makes the worker close its own loop before reporting.

**Part A - the plan is hardened before any dispatch:**

- Every task enters the plan with observable acceptance criteria - the exact observations that will prove it done. These become the worker's definition of done (3.2) and the observation standard applied to it (2.1). A task whose criteria cannot be stated is not understood yet: think further or split. (The criteria live in the milestone document's task spec - the ledger stays one line per task.)
- Task sizing rule (resolves "scoping tasks smaller?"): a task is right-sized when its definition of done is fully self-checkable by one worker inside its own isolation unit. Smaller is not the goal - checkable is.
- Edge cases are enumerated per task at plan time and written into the task; the worker implements against them, the reviewer later hunts beyond them (resolves "foreseeing edge cases for plan hardening").
- Where tasks touch, the plan states the contract exactly - shape, behaviour, who owns the boundary. A cross-task interface mismatch is the one defect no single worker can catch from inside its task.
- The plan gets the same do -> verify treatment as code (resolves "applying verification turns to the planning process"): a fresh high-effort reviewer that did not write the plan hunts it before the first dispatch, for every plan - ambiguities, missing criteria, unnamed edge cases, interface mismatches, mis-sized tasks, wave-order blockers. One bounded round: hunt -> fix -> scoped re-check; if the re-check still finds a load-bearing defect, the plan goes back to the drawing board and the redrawn plan gets its own fresh round (the bound is per plan version) - re-planning is cheaper than dispatching a defective plan - and a planner-reviewer disagreement is adjudicated not by the plan's author but by a fresh high-effort reasoner (the architecture decision right of section 11), with the ruling recorded in the decision record of section 9. A plan defect multiplies across every task it dispatches, which makes this the cheapest review in the whole system. A separate pre-planning stage is not adopted: the criteria, edge-case and contract requirements are the "plan for the plan", enforced as content instead of ceremony.

**Part B - the worker's turn ends at "observed correct", not at "claims done":**

- The dispatch carries the task's definition of done (from the plan's acceptance criteria), the observation standard for its change class (2.1) and the known defect classes (3.1).
- Before reporting, the worker self-verifies: observe the behaviour in its own environment, break the code under each load-bearing test and watch the test go red (2.1), walk the named edge cases, check its work against the defect classes. The report states what was observed, never "tested".
- Review then confirms instead of discovers: the reviewer starts from the worker's observation record and hunts beyond it. A defect the reviewer finds that the worker could have self-caught is also a process finding - it feeds the register of 3.1, and on repetition tightens the dispatch. The system converges toward first-turn robustness instead of paying for the same discovery forever.

**Why this attacks the regression:** every mechanism moves a check from the most expensive seat (a rework round through a reviewer reconstructing context) to the cheapest one (the plan before any work exists, or the author with everything already in context). Turn 1 gets slightly heavier; rounds 2+ stop being the norm and become the exception reserved for genuinely novel bugs. Effort defaults follow: builders default to medium (raised only for genuinely hard tasks); verification effort follows the ladder of 2.3, with high as its default for behaviour-changing work; plan review at high.

## 2. Verification: raise the quality, right-size the cost

### 2.1 A verification standard based on observation, not activity

The recipe's "test visually when the change is user-facing" proved far too weak - it was the single most expensive gap hit in the project: three defects shipped with a fully green unit suite and made features unusable. Adopt the field formulations:

- "A claim about behaviour or appearance that was never observed is not verified." "Tested" is unfalsifiable; "the failure was reproduced, then the fix was reverted and the test went red" is not. Define the verification standard per class of change, stated as an observation rather than an activity: whatever the domain (a browser, a rig, a dataset, a device), name what must be observed for each class of change, and forbid claiming verification without it.
- Mutation testing as the review standard: "break the code under each load-bearing test and watch it go red for the right reason". In the project this found more real defects than everything else combined - a test that cannot fail was by a wide margin the most common defect of the whole project. Make "break it and watch it go red" part of the definition of done for the author rather than a review activity - it is far cheaper for the author than for a reviewer who must first understand the code.
- Falsify the fix, not just the bug. The recipe already has "reproduce the bug end-to-end" - good; add its mirror: a fix does not merge until something goes red when the fix is reverted.
- "A reviewer hunts, it does not check a list." The most valuable findings came from enumerating paths nobody had named, not from verifying the reported ones.

### 2.2 A bounded fix loop

Without a bound, review rounds do not converge - and everything that mattered was found in rounds one and two. Adopt: three rounds maximum, each round being one fix plus a scoped re-review of the fix diff; after that, the supervisor adjudicates each open finding with a recorded ruling (a ruling that binds future work lands in the decision record of section 9; a one-off disposition on a single finding is noted in `findings.md` and dies with it), and a load-bearing finding still open goes to a fresh agent one tier up - one effort level up the direct scale of section 4, or the higher capability class when already at its top; if the top of both scales cannot close it, it becomes an owner decision, recorded like any ruling. Cosmetics are banked, not fixed - only defects earn a round, otherwise the loop never ends. Banked items land in the open-findings home of section 5.

### 2.3 Verification cost must scale with the task

The recipe currently prescribes one fixed, expensive shape of verification ("the supervisor or a flagship-tier reviewer checks every worker's output"). In practice:

- For really easy tasks, use a worker-tier model for the verification as well - for a reasonable token usage.
- Sometimes a worker does a job that takes substantial time and tokens (e.g. rewriting comments across code files). In this case, reviewing is not reasonable - it doubles the time and the amount of wasted tokens.

So: verification depth and verifier tier scale with the task's difficulty and nature - do not hardcode a single reviewer tier.

**Solution - the verification ladder.** Verification depth is assigned per task at planning time, recorded in the ledger next to the tier, and chosen by blast radius and reversibility, not by the effort spent building:

- Mechanical, no behaviour change (comment rewrites, renames, formatting): the worker's self-checked definition of done plus a worker-tier low-effort spot-check of a small sample of the diff - mechanical errors are systematic, so any few files reveal them; no full review.
- Simple, low blast radius: a worker-tier (low or medium effort) review of the diff.
- Behaviour-changing feature work: full review at high effort under the 2.1 observation standard.
- Load-bearing or risky (auth, personal data, money, concurrency, public contracts, destructive migrations): high or xhigh reviewer, full standard, no shortcuts.

The floor is never trust alone: the cheapest gate is self-check plus spot-check. Deciding the depth at plan time makes it policy instead of per-dispatch improvisation.

Two clarifications. First, the 2.1 standard and this ladder are orthogonal axes set together at plan time: 2.1 names what must be observed for a class of change (the instrument), the ladder sets how deep and by whom (the risk); the 3.3 block carries the 2.1 standards, the ledger records the depth. Second, discovered blast radius overrides planned depth: when the build reveals a riskier surface than planned, the supervisor raises the depth the moment it is discovered (the worker's report being the usual messenger) and records it in the ledger - after planning the depth may only be raised, never lowered.

## 3. Prevention: convert findings into fewer runs

These mechanisms attack the need for verification runs, which is exactly the priority of this revision.

### 3.1 A defect-class register with a promotion rule

The same defect classes recurred two to five times each in the project, each rediscovered fresh at full review cost. Keep a register of defect classes, with a promotion rule: a finding seen twice becomes a preventive rule in the dispatch. The agent called this the highest-leverage mechanism in the whole system: "it's the difference between a review that catches defects and a process that stops producing them."

Solution - home: the register is a section of the dispatch guide of 3.3, so prevention lives in one place. An entry is created at the first sighting (status: watching) and promoted to a preventive line at the second - the register, not `findings.md`, is what persists across fixes, which is what makes "seen twice" detectable at all. Each entry names the class, the evidence (where it was seen) and, once promoted, its preventive line. A dispatch carries only the register entries relevant to the task - selected by the supervisor at composition, by risk area rather than by the 2.1 observation class; universal classes (e.g. a test that cannot fail) ride along with every code task. The register falls under the size-cap-and-compact rule of section 13, with its compaction move named: once promoted, an entry keeps only the class and its preventive line (the evidence drops); sibling classes merge as the cap nears. An entry is retired only when its class can no longer occur (the mechanism it guarded is gone) - never merely because the prevention works.

### 3.2 A self-checkable definition of done

Most rework comes from things the worker could have checked itself and did not, because "done" was implicit. Every dispatch carries a definition of done that the worker can self-check before reporting.

### 3.3 The dispatch prompt as a first-class artifact of the brain

Workers typically do not read the brain at all - they read one prompt. So the brain's real output surface is that prompt, and today the supervisor improvises it as prose: retyping the same constraints every dispatch is the largest repeated token cost in the whole workflow, and it drifts - a paraphrase that is slightly wrong ships a wrong instruction to every agent in the wave.

- Make the dispatch composable blocks with stable names: environment constraints, safety rules, verification standard, known defect classes (see 3.1), reporting format. The dispatch quotes block names; the supervisor writes only the task-specific part. One fix to a block fixes every future dispatch.
- Define what a dispatch contains: the task brief, the interfaces it touches, binding constraints, the exact skills to use, the reporting format - and explicitly never the session's history. (A handoff note of section 5, distilled to a line, is part of the brief - the exclusion bans raw session narrative, not recorded decisions.)

Solution - home and composition: a dispatch guide in `guides/`, supervisor-owned, holds the named blocks (environment and isolation, safety rules, verification standard per change class, known defect classes, reporting format). The blocks are the single home of the rules they carry - other docs point at them rather than restating; where a rule must genuinely appear twice, the pair is declared as a duplicate and the brain lint of section 13 gains a check comparing declared pairs - the third thing that fails when the copies part. Composing a dispatch means citing each needed block by name and including its text verbatim, plus writing the task-specific brief. This is what resolves the cost finding above: the expense and the drift both came from re-deriving and paraphrasing the constraints at every dispatch - a verbatim copy of a canonical block is mechanical, costs no reasoning and cannot drift. Workers keep reading one prompt, not the brain (plus exactly the skills that prompt names, and the bounded pull of section 10).

(The agent's own ranking, if the recipe takes only three things from its whole feedback: the dispatch as a composable artifact, the defect-class promotion rule of 3.1, and the lifecycle split of section 13 - the first cuts repeated tokens and drift at once, the second stops paying for the same defect five times, the third keeps the brain from silently going out of date.)

## 4. Effort levels: use direct terms

- The "worker/senior/..." terms were not enough to distinguish between effort levels. Abstracting that was a mistake: for effort, use the direct terms straight from the agents' terminology - **low, medium, high, xhigh, max** - which are agent-agnostic anyway, and exact (precise). Model names still never enter the brain; this is only about naming effort.
- The harness was not able to spawn an agent at a specific effort out of the box - I had to ask for agent definitions to be created, ending with a matrix of definition files: each effort per each model. Account for this.

Solution: adoption verifies that the harness can dispatch a subagent at a named effort; where it cannot out of the box, creating the needed agent definitions (the capability-class x effort matrix) becomes an adoption step, so the team guide's effort prescriptions are executable from day one; where the harness supports no project-scoped definitions, adoption falls back to naming the effort in the dispatch text itself and records the limit in `guides/harness.md`. The definitions are harness configuration: they live in the project folder (in the harness's own config location) but outside the brain, and they are the one stated carve-out from the recipe's agent-agnostic rule - model names may appear in these files, never in the brain. This does not revive the discarded "mapping outside the repo" idea: effort terms stay direct and in the brain; only the harness files name models.

## 5. Tech debt and open findings: one home, a lifecycle, a wave gate

The agent came up with noting tech debt in the ledger on its own initiative - that is a great idea for noting the findings; keep the behaviour. Everything around it needs fixing:

- Content: agents dumped in there info that should have been only in the PRs (the detailed memory) or in the code itself. Keeping tech debt only is the way to go.
- Home: the tech debt notes accumulated in the ledger as the waves went, and every agent reading the ledger paid tokens for them. An even better solution is likely a dedicated document, so no tokens are wasted on agents reading the ledger - decide the exact home. Related field finding: a real wave also needs a recorded channel for what a not-yet-started task must know (decisions made at a review that its future builder cannot derive) - give it an explicit home too.
- Lifecycle: these records contain no history, and an entry is deleted the moment its item lands - in the project, the open findings accumulated until thirty entries were already fixed. Findings need an owner, a trigger and an expiry; re-verify them on a cadence and delete on sight.
- The wave gate: tech debt must not accumulate as waves go. Tech debt gets solved before proceeding to further waves; if after a wave a problem is found regarding previous waves, it gets solved before proceeding to the next wave. (Whether the cosmetics banked by the fix loop of 2.2 also fall under this gate is yours to decide.)

**Solution.** One document per plan: `findings.md`, sitting next to the ledger, written by the supervisor like everything else in the brain. Two sections, one shared bar: one line per entry, no narrative - detail lives in the PR or the plan doc, never here.

- **Open findings** - defects, tech debt and the cosmetics banked by the fix loop of 2.2. Per entry: what and where, a resolver (the task, agent or human that will act - named explicitly; "owner" is avoided as a field name because everywhere else it means the project owner), the event that resolves it, and an expiry counted in waves. An expired entry cannot sit: at the gate the supervisor fixes it, re-affirms it once at most (a new expiry with a reason - a second expiry without a fix forces the fix or the graduation below), or graduates it. Since defects and tech debt cannot cross a gate anyway, expiries in practice govern the entries allowed to live longer: banked cosmetics and owner-blocked items.
- **Handoff notes** - what a not-yet-started task must know (decisions made at reviews that its future builder cannot derive), keyed by task ID; a note, distilled to a line, is part of that task's brief, not session history. The supervisor copies it into the task's dispatch - a re-dispatched task must still find it, so it is deleted only when the task lands; a note that turns out to be a lasting convention graduates to a guide instead of dying with its task.

The ledger stays one line per task, so agents reading the ledger pay nothing for findings; a finding reaches a worker only through its dispatch. Lifecycle: at every wave gate the supervisor re-verifies each entry against the repository and deletes on sight whatever is fixed, obsolete or claimed. The gate itself: defects and tech debt are fixed before the next wave starts. Tasks created at the gate (fixes, polish) enter the ledger like planned ones - the supervisor writes their acceptance criteria, their edge cases and any interface contracts they touch, and assigns their verification depth at creation; they skip plan review (they exist because of a review) but never skip the ladder of 2.3. Banked cosmetics fall under the same gate, but as one batched low-effort polish task per wave (dispatched only when the bank is non-empty) - never as review rounds, which is what keeps the fix loop of 2.2 bounded; the owner may promote any cosmetic to defect. Deferral is the owner's alone: a finding that legitimately outlives the plan graduates with the owner's explicit sign-off - into the next plan's input when it is deferred work (planning picks it up there), or to `owner/todo.md` only when it needs the owner himself (an action or a product decision), phrased in plain language like everything owner-facing; items the owner later accepts for the build return as next-plan input. An agent never relabels debt to clear the gate, and an entry blocked on the owner stops gating waves that do not depend on it (this is exactly the moment the wave cadence of section 11 yields and the owner is interrupted). Findings that surface outside any active plan (adoption, maintenance sweeps) route to the same two homes - `owner/todo.md` or the next plan's input. A plan cannot close with a non-empty `findings.md`: plan close runs the gate one last time - a terminal polish task if the bank is non-empty, then owner-signed graduation for whatever legitimately remains.

## 6. Code comments discipline

Three problems observed:

1. Comments are written excessively verbose.
2. Comments referenced the ledger (task/wave notations). They must not - not only because the next plan reuses the same notations for tasks and waves, but because it ties the code to the project brain, which is incorrect: code comments are for the codebase, they are about the product, not about the workflow and not for the project brain. If the code gets separated from the project brain one day, it must not carry comments that make no sense.
3. Files that are public (e.g. index.html, favicon.svg) must not expose any comments at all - the agent was writing comments into them, which leaks internal data to the public.

What works and stays: reasoning that belongs next to code goes into code comments - that part worked well in the project (the port allocator's comments were genuinely good).

## 7. Documents: one writer, an owner for every doc, a home for every fact

### 7.1 Workers write no documents at all

The rule "workers never write to `architecture/`" worked - no worker ever wrote there. But it left a hole, and the hole filled itself: the project's README was the only documentation file workers were allowed to touch, so every task that changed dev-environment behaviour wrote its reasoning there. It bloated to 477 lines / 3,597 words - the biggest document in the project apart from the original prompt, bigger than the ledger and every guide combined; eight tasks later, 120 of those lines were about port allocation, much of it duplicating comments already in the code. The proximate cause was the supervisor itself: its dispatches explicitly instructed workers, in as many words, to update the README - so the workers were not routing around the design, they were following orders that contradicted it. The dispatch layer must obey this rule too.

The consolidated rule:

- Workers write code, tests and their PR description. That is it - no documents at all, of any kind. The worker reports what changed; the supervisor writes the doc. The information already reaches the supervisor in writing - the worker's PR description is the detailed record of the work; a doc edit on top duplicates it into a second place, and a second place with no owner and no size limit grows without bound.
- Every standalone document is the supervisor's - not just the ones under `architecture/`.
- Reasoning that belongs next to code goes in code comments.
- Operational behaviour that a future agent needs while working gets a home in the brain (e.g. a `guides/dev-environment.md`). In the project it had none, which was the real gap - that is why it landed in a README by default.

Solution - reconciliation with the survival protocol of section 11: "no documents at all" means no brain or doc writes. The ledger claim and every status change are the supervisor's writes - it claims at dispatch and updates on the worker's report. Resources: the supervisor allocates each worker's isolated set at dispatch; the one exception to "no documents" is the mutex board for non-duplicable resources - a worker records its claim and its release there itself, the moment they happen, because a release recorded only at report time would hold the mutex for the whole task; the wave-gate sweep clears stale claims left by dead sessions. Beyond that, the worker's half of the survival protocol is code-side: commit and push its branch before reporting, and report from the repository state.

### 7.2 Every doc needs an owner and an update trigger (the handbook incident)

`handbook.md` was not getting updated at all after the adoption: waves of tasks were implemented, the app was being built, but the handbook was untouched, so the owner had no idea how to run the app and see for himself what had been built and "touch" the product. The root cause, in the agent's words: "nothing said who owned that file". The fix that project adopted, worth baking into the recipe: the handbook is updated in the same pass as the ledger whenever a wave changes what the owner can see or do. Also a content bar: the handbook explains operating the product, not the project brain - I had to separately ask to remove the brain-related details as excessive, since the owner already knows how to use the brain.

### 7.3 A home for the harness's own limits

A dedicated document for the harness's own limits, distinct from how the project builds: command timeouts, parallelism ceilings, memory contention, output truncation, path and shell differences. These are what agents actually trip over, they are invisible in the code, and each one costs a wasted run to rediscover (in the project, a task that outgrew the single-command timeout parked five tasks before it was understood).

Solution - home: `guides/harness.md`, supervisor-owned; a limit is recorded the first time it is hit - the wasted run that discovered it is the update trigger. Boundary against the dev-environment guide of 7.1: that guide describes the project's own mechanics; `harness.md` describes the agent tooling's limits - if it would still be true with a different project, it belongs in `harness.md`.

## 8. `business/` becomes the product spec, written at plan close

The current usage of the `business/` folder is ambiguous and the AI does not really write there much. Redefine it:

- Meaning: `business/` is the technical spec of the app. The accompanying quality-assurance rule: this spec should be able to replicate the whole app in case the code is lost - not that the code can be lost, but this is a good guidance idea for keeping a good-quality spec. The spec is purely product-related: stripped of brain terminology and plan notations (task and wave abbreviations), like the code of section 6 - it must still make sense if one day separated from the project brain; the plan-close conversion translates plan language into product language.
- Update trigger: whenever a plan implementation is finished, before we archive the plan, update the product documentation by "converting" the plan into documentation. This is clever because the plan dictates exactly how the product should work (in regard to what the plan specifically changed or added - not the whole product). We keep all the accurate details and make the documentation extremely efficient just by refactoring the business docs on every plan finish - no extra tokens wasted mid-waves or mid-tasks.
- Even better: base the spec creating/updating not only on the plan, but also on the prompt that stated what the plan is needed for (when it was an .md document as well). The full flow: prompt/spec, what is needed to do (owner) -> plan (AI) -> plan implementation (AI + owner) -> product specs (AI).
- The general principle behind this, seen independently in the field: never let plan documents be the only home of domain truth. Plans get archived; the rules inside them do not stop being true. Anything that outlives the plan must be moved out before the plan closes - product truth graduates into `business/`, conventions that outlive their task graduate into a guide, and newly settled questions graduate into the decision record of section 9 - all before the plan is archived (in the project, rules that ten screens followed lived only in per-task material that gets deleted as tasks land - they were on their way to being lost). The plan template should say so.

## 9. Memory: decide what deserves remembering (needs proposals)

Settled: the detailed memory goes to the PR bodies only - duplicating it a second time in the docs has no meaning. `concise.md` gets "lobotomized" every time we refactor/distill the docs, which is fine for its actual purpose. The open question is more general: what do we really need to memorize in the brain? Come with proposals. Field input to weigh:

- The per-executed-plan `memory/` folders with a file per milestone were, in practice, a third copy of what `concise.md` and the PRs already held, and nobody ever read them. Either drop them or make them the only home of something (e.g. caveats that never reach a PR).
- A decision record: one entry per settled question - what was decided, why, and what was rejected. Rejected alternatives are the expensive half: without them, every new agent re-proposes the thing already ruled out, and that reasoning is paid for again each time. Three lines per entry, not a page. In the project, decisions lived only in PR bodies - the one place nobody re-reads - so settled questions kept getting re-proposed.

**Solution.** `memory/` holds exactly three things; detailed memory stays in PR bodies only, as settled above:

- `concise.md` - the compacted chronology, as today.
- `decisions.md` - the decision record: one entry per settled question - what was decided, why, what was rejected - three lines maximum each. It is part of the planning read set, so ruled-out ideas stop being re-proposed and re-paid. Written by the supervisor at the moment a question is settled - an adjudication ruling (2.2), an owner ruling, an architecture or plan-review ruling: settling and recording are one act. Falls under the size cap of section 13; compact by merging superseded entries (a newer ruling on the same question replaces the older).
- The per-plan folders stay, redefined as the only home of caveats that never reach a PR: gotchas that span tasks or emerged between them during execution, per milestone. Anything already in a PR, in `business/` or in a guide never gets a copy here, and a milestone with no such caveats writes no file - absence is the healthy default. Their reader, so they stop being write-only: the plan reviewer of any later plan touching the same area reads that area's caveat files as hunt material - found by pointer, never by scanning: when a caveat is written, the `business/` doc or guide of its area gains a one-line pointer to it. A caveat that keeps mattering graduates to a guide or `business/` at that point and is deleted here. The folders obey the size-cap rule of section 13.

## 10. Skills: routing, wording, reconciliation

- Map task type to skill set, once, in the brain (shape: "backend change -> TDD + the backend skill; anything touching auth or personal data -> + the security-review skill"). Today the supervisor hand-picks per dispatch, which is both repeated work and a place to under-name - if the security skill is forgotten on a task touching credentials, nothing catches it. A table makes the selection a lookup rather than a judgement, and makes an omission visible.
- Allow a bounded pull, and require it to be reported: a worker reads what its prompt names; if it hits a domain the prompt did not cover, it takes that skill from the index and says in its report that it did. The omission then feeds back into the mapping instead of being silently worked around. (Absolute prohibition has a real failure mode: a builder that hits a question its prompt did not anticipate has no permission to read the skill that answers it.)
- Wording: the brain's skills are plain documents, not skills registered with the agent tooling. A supervisor told a subagent to "load the skills" and the subagent went to a loader that could not find them - they are not installed in the harness's skills directory, and they should not be. Be explicit that "loading the skills" means reading them from the project brain's skills directory - everywhere, including in the skills index itself, since that is where someone confused would look (in the project, only the team guide warned about the wording).
- Reconcile borrowed knowledge: skills, checklists and conventions adopted from outside describe a generic project, not yours. Require a reconciliation pass after the thing they describe is actually built, or they will confidently teach the wrong mechanism.

Solution - home: the task-type -> skill-set table lives in the skills index (`skills/00-index.md`), which also carries the wording warning (the team guide keeps its copy - a deliberate safety duplication, declared for the lint check of section 13); a bounded pull reported by a worker is the trigger to update the table, by the supervisor, at the wave gate.

## 11. Team execution: field additions

Confirmed working, keep as is: the resources allocation (e.g. ports) works great for the subagents, perfectly. One gap and several additions:

- **The owner is a resource consumer too.** The owner himself had no allocation: it was not taken into account that the owner would also like to run the app for himself, without colliding with the subagents nor with other projects on the dev machine. Reserve the owner his own resource set.
- **One agent per isolation unit at a time, including the reviewer.** The recipe covers workers not sharing resources, but in practice the reviewer worked in the builder's worktree, and concurrent access to one test database produces failures that look exactly like flaky tests - hours get burned chasing them. Whatever the unit is (a worktree, a container, a rig, a database): state the unit, state the handover, and never hand over implicitly.
- **Every command names its own isolation path.** Agents repeatedly edit outside their worktree via relative paths.
- **Never go outside the project folder.** Copy this rule into the recipe.
- **Never hand a path to the operating system to open or execute** - no `Invoke-Item`, `Start-Process`, `start`, `explorer`, `notepad`, and no running an interpreter shim by its absolute path. Windows opens whatever the file type is registered to, in a window on the owner's screen. Read a file with a file-reading tool; run a tool by name and let the shell resolve it. (Copy this rule into the recipe as well - it is from a project using the brain: Notepad windows were randomly opening on the owner's machine, so I asked the coding agent to craft a rule so that never happens again; the text above is that rule, verbatim.)
- **Identity before destruction.** Any rule about stopping, deleting or pruning must specify how the target is identified, not just what may be touched. A name or a command line is not identity - command lines are identical across worktrees; a handle captured at launch or a working directory is. Agents break this rule reasoning from the name.
- **A survival protocol, because sessions die mid-task.** Claim before starting; commit and push before reporting - and report from the repository state, not from memory; update status at the moment it changes rather than at the end. Any of these skipped once produces either lost work or a lying ledger. The recipe has the ledger half of this, but not the work-preservation half: in the project, a fix round was reported as pushed while every file sat uncommitted, and a routine revert nearly destroyed the work.
- **A worker does not delegate.** Anything it spawns inherits none of its confinement - not the worktree, not the resource scoping - so a sub-agent of a worker is an unbriefed hand in a shared checkout. A task that seems to need two hands was sized wrong.
- **Wave cadence.** Run wave after wave without asking for a go-ahead - the owner interrupts when they want to. (This raises the throughput of the whole project.)
- **Decision rights.** The recipe frames the owner as a partner but does not say who decides engineering questions. The rule that worked: the owner decides product behaviour; a high-effort reasoner decides architecture and trade-offs; the supervisor adjudicates review disagreements.

Solution - two carve-outs settled elsewhere bind these bullets: a plan-review disagreement is adjudicated by a fresh high-effort reasoner, not by the supervisor that authored the plan (section 1); and the wave cadence yields the moment a finding is blocked on the owner (section 5).

## 12. Browser testing: a pinned automation browser, the owner's browser for the right moments

In the parallelized workflow, the agents using my own Chrome browser was a pain: they opened and closed tabs, resized the whole window, and so on, while I was working. A dedicated automation browser (e.g. Playwright) was the better decision - never the owner's own window. Still, driving the owner's real browser stays useful for specific cases: especially at the end of a plan (or of a frontend milestone, if that is the case), testing together with the owner in his browser is a good thing; or for demonstrating the work done.

## 13. Structural token-economy rules

All from the field, all serving the same goal - the brain stays small, current and checkable:

- **Split by lifecycle - invariants, state, history - never mixed in one file.** Invariants (rules, conventions, constraints) change rarely and are read constantly; state ("what exists now") changes often; history changes never and is read almost never. Most brain rot comes from a state paragraph buried inside an invariant document - the reader must load the whole thing to find the one line that decayed. Separate files, separate update triggers, separate re-read cadence. (The recipe's folder labels already lean this way; make the never-mix rule explicit.)
- **Define the cold-start read set explicitly, and give it a budget.** Name the exact documents a fresh session reads before doing anything, and cap the total. If the set grows past the budget, something must be compacted or dropped - not appended.
- **A size cap per document, by purpose** ("a guide is under N words"), **with exceeding it as the trigger to compact** - not a reason to split into two documents nobody indexes.
- **One fact, one home, everywhere else a pointer.** Duplication does not just cost tokens, it costs correctness: copies drift and the reader cannot tell which is current. Where a fact genuinely must exist twice (two languages, two runtimes), require a third thing that fails when they part.
- **Write the rule, not the story.** The single exception worth carving out: an incident where the story is the argument - typically safety rules, where "this actually happened" is what stops an agent rationalising past it. Everywhere else, the narrative is the most expensive and least useful text in the brain.
- **Delete rather than archive - version control is the archive.** An archive folder inside the brain is read-set pollution that indexes must route around and readers must learn to ignore. The project deleted its `owner/archive/`. Suggested rule: archive only during adoption (the recipe's copy-before-superseding safety for pre-existing docs), sweep it once superseded, delete thereafter. Decision: the field suggestion is overruled for the two named folders - `owner/archive/` and `plans/archive/` stay, as my browsable history of two distinct domains - `owner/archive/` exists so I can rapidly check whether I forgot something, nothing more; `plans/archive/` is the original snapshot of what was planned, kept just in case something needs a look back (handier than git archaeology, and the place to decode the task and milestone abbreviations other records cite); an archived plan may be deleted at any time at my discretion - contained by rule instead: indexes never list archive contents (a tightening of the recipe's current "never list every archived or dated doc"), agents never read archives during work (nothing current may live there - a plan is archived only after the section 8 close flow has drained it into `business/`, guides and the decision record), and no other archive-like accumulation may exist anywhere in the brain - everything else is deleted on sight once drained. The adoption-time root `./archive/` does follow the field suggestion in full (archive during adoption; sweep once superseded; after adoption nothing new lands there and the emptied folder is deleted) - new text for the apply session to write, since today's recipe only says to copy before superseding.
- **Every claim about the artifact points at the artifact** - a rule with no path, symbol, or command next to it cannot be verified and will silently rot; with one, staleness becomes detectable by a script instead of by a human noticing.
- **Make the brain lintable.** Structure the machine-readable parts so a script can check them: dead links, orphaned documents, tasks whose status contradicts the repository, findings older than a threshold, documents over their size cap. A brain nobody can lint decays at exactly the rate nobody notices.
- **`todo.md` done items.** "Keep only recent important done tasks for context" decayed into a duplicate of decisions already recorded where they bind - the project removed the section entirely. The better rule: a done item is deleted once its decision is written into the doc that enforces it.

Solution - who sets the numbers: the recipe fixes only the structural bounds this document already fixes (three review rounds, three-line decision entries, one plan-review round); every sizing number - document caps by purpose, the cold-start budget, the findings expiry (the adoption number is the default and the maximum; an entry may carry a shorter one) - is chosen per project at adoption (the supervisor proposes, the owner confirms), recorded next to the rule it bounds, and enforced by the brain lint. The recipe prescribes that each bound exists, never a universal number.

Solution - one rule added at this session: **every plan-scoped reference names its plan.** Task, wave and milestone identifiers restart with every plan - two plans both contain a task #1 - so any reference to one of them outside its own plan folder (PRs, memory, findings, decisions, owner docs) also names the plan it belongs to; a bare identifier becomes corrupted data the moment the next plan starts. This is also what keeps `plans/archive/` useful as the decoder of cited identifiers. The code and `business/` are the exception in the other direction: they carry no plan references at all (sections 6 and 8).

## 14. Recipe versioning and updating existing brains

- As I do these iterations on the brain kit, there must be some sort of version or revision tracking for the recipe, so that when I tell an AI to update an existing project brain according to the latest recipe, there is a way for it to distinguish the current version the brain follows. You decide the exact mechanism.
- Add to @README.md the instruction for how to update an existing project brain (today it only covers fresh adoption).

**Solution.**

- `recipe.md` carries a version in its front matter (front matter to be added - the recipe has none today; keep it parseable): an integer equal to the last applied iteration ID - applying this iteration makes it version 3 - bumped by every applied iteration.
- A brain records the version it follows at adoption or update: one line in `AGENTS.md`, the one file every brain has and every session reads.
- The README update instruction: the owner pastes an update prompt pointing at the recipe; the agent reads the current recipe and the brain's recorded version. Equal versions mean "already current": report so, and audit only if the owner asks for a drift check. A lag is reported to the owner and always triggers the full audit of the brain against the recipe (the recipe is small, so the audit is cheap - and it catches unrelated drift while it is at it); the agent then proposes the migration in one batch, applies it with the owner's approval, and bumps the recorded version. No per-version changelog: the audit replaces the delta.

## 15. Confirmed keepers - do not churn these

From the same project, what held up unchanged and earned its place: routing indexes everywhere; capability classes rather than model names; progress-not-time; the single writer of the brain during execution, with doc commits straight to main; the PR as the detailed record of the work; waves sized at dispatch to what the machine carries; cleanup as part of the task; "no secret values, ever"; the plain-language rule for everything the owner reads; the cold-walk self-check at the end of adoption.

The one singled out as most load-bearing: the brain having a single writer during execution - nothing drifted, in a project where eighteen agents wrote code simultaneously.

## Discarded during consolidation

For the record, so nobody re-proposes them: two of the project agent's suggestions were dropped because they contradict my own findings above (the agent had not read my notebook).

- "State is updated on merge, not on milestone" - proposed twice (the second time for the business docs specifically: the agent attributed a whole phase of business docs describing a product that no longer existed to their update being tied to a milestone rather than to each merge). Rejected: per-merge doc updates are exactly the mid-wave token spend that the plan-close conversion flow of section 8 avoids. What is taken from the observation anyway: `business/` needs an explicit write trigger - the recipe today never says when it is written - and section 8 defines that trigger.
- "Hold the class-to-model-and-effort mapping outside the repo entirely, so a cost policy change touches no document" - rejected: effort levels are now named directly with the agent-agnostic terms of section 4. Model names staying out of the brain is unchanged.
