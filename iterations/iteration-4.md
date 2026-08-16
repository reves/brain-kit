---
Iteration ID: 4
Status: applied on 2026-08-03 , manual review
---

**First, read the rules: `@/iterations/00-iteration-rules.md`**

# Cutting waste: what agents write, when tests run, what tools get built

The findings below come from watching real projects that run the project brain; the ones that name a version were on the iteration #2 recipe (the outdated one). Each section notes where iteration #3 already addressed part of the problem. I collected my own observations and, for the PR finding, asked an agent from one of those projects for a structured answer; its feedback matched my own reading, so nothing was discarded this time.

One thread runs through all four findings: waste. Tokens burned on records nobody will ever read, hours burned on re-running tests and on reinventing tools that already exist. **As always: solve everything in a general-purpose way - the recipe stays a seed for many different projects and owners.**

**Note (2026-08-03):** I delegated the settling and the applying to the consolidation session in one go. The **Solution** blocks below are final; the apply step of the same session implements them into `recipe.md`.

## 1. PRs were asked to be memory, and became a token drain

I checked what agents actually write into PR bodies - the PR being the brain's "detailed memory" - and they dump an insane amount of information there: a big part of it redundant with the brain anyway, the rest detail so fine nobody will ever need it. So I found a potential token-drainage source. The question to settle: what useful information does a PR actually need to carry?

I asked an agent from one of those projects exactly that. Its answer is a reframe I adopt (condensed here; the bolded quotes are its own words):

- **"A PR is not memory. It is a staging area. Anything durable in it is a promotion that has not happened yet."** Of the four parts a good PR body held in that project, three already have homes in the brain: a decision with its rejected alternative belongs in the decision record, something found and deliberately not fixed belongs in the open findings, a rule future tasks must follow belongs in a guide. Only "what changed and why" has no other home. Since the supervisor promotes durable content at merge - that is already the rule - the PR's copy of it is redundant by design, not by accident. The bloat is not agents being verbose; it is the recipe asking one artifact to be both the working record and the archive.
- The two big drains it named from its own session: **verification evidence stored at archive fidelity** - mutation tables of fifteen to thirty-eight rows, chunk-by-chunk test counts, measured pixel boxes, lists of areas examined where nothing was found. Each had real value for about a day: the mutation table disciplines the builder into actually doing the work and lets the reviewer replay it, and both uses are consumed before merge; none is worth keeping at full fidelity forever. And **the same content written twice** - the builder writes a full account in the PR body and a full account in its report to the supervisor; the supervisor reads the report, so the PR body is a second deposition of the same material for no additional reader - the clearest waste it could point at. Pure recipe cost, not agent misbehaviour. A third, smaller drain: **agents restating brain rules in PRs to show they followed them** - noise, and a sign the dispatch implicitly asks them to prove they read the rules.
- Not "shorter" - the wrong axis. What earned its keep, both nearly free: **"what was left deliberately, and why"** - this is how a finding reaches the findings bank instead of dying with the task. And **confessions** - three separate agents reported that a test they had written was worthless, before anyone caught it. Enormously valuable at the cost of three sentences; a rule that rewards brevity must not accidentally suppress them.
- The shape it proposed: the PR body holds what changed and why, what was decided, what was found and left, and anything surprising the code cannot say itself - one page, hard cap. Verification evidence is written once, to the reviewer and the supervisor, never into the permanent record; if it must live on the PR at all, it goes into a comment - clearly ephemeral, no curation expected. The rule that makes it stick: **"if it belongs in the brain, promote it and do not restate it here; if it does not belong in the brain, it is evidence, and evidence is written once."**
- Its caution about generalising: the PR body feels dead there only because that project has an unusually strong brain and an active supervisor doing promotion at every merge. **"On a project where nobody promotes anything, the PR body is the only memory there is, and trimming it would be destructive. The recipe should probably state the dependency out loud: you may thin the PR exactly as much as your promotion discipline is real."**

### Solution

Adopt the reframe wholesale. This deliberately revises two iteration #3 statements ("the PR as the detailed record of the work" among the confirmed keepers, and "the detailed memory goes to the PR bodies only" in its section 9) - recorded here so the old meaning is not re-proposed. The PR remains the task's record, but of what changed and why: staging fidelity, never archive fidelity.

- The recipe defines the PR description by the four-part shape above, hard-capped at one page, with the promotion rule stated next to it: durable content goes to its brain home the moment it settles and is never restated in the PR - and brain rules are never restated to prove compliance.
- Verification evidence gets exactly one home: the builder's report. It reaches the reviewer inside the review brief (already the recipe's flow); it appears on a PR only as a comment - ephemeral, uncurated - when the merge authority wants it in view.
- The dispatch's reporting-format block asks for observations and surprises, never for proof of rule-following - killing the restatement at its cause.
- Deliberate omissions and confessions are declared welcome in the recipe, so the cap never squeezes them out.
- The dependency is stated out loud: the cap is safe exactly because promotion is real - every durable line has a home that actually receives it.

## 2. Test suites run after even the smallest change

From the same projects: a big drain of development hours - agents run the test suites after the smallest changes, over and over. Either the planning must account for this or the workers' own loop must batch the testing; one way or the other, testing time has to become efficient. Iteration #3 defined what the final verification walk must observe, but never said when suites run while building - so nothing stopped a builder from running everything after every edit.

### Solution

Batch the runs; never thin the verification. Iteration #3's hard boundary stands: the do -> verify rounds are not sacrificed, only scheduled.

- In the builder's loop: while building, run the narrowest check that answers the current question - one test, one file, a type check - never the whole suite. The full walk of the definition of done, suites included, runs once, when the builder believes the task is done; after a fix round it runs again scoped, like the re-review, to what the fix touched.
- At the plan level: expensive suites (end-to-end, integration, the whole suite) belong to batch points - a task's completion walk, the wave gate - never inside the edit loop.

## 3. Comment verbosity is still insane

The verbosity of code comments is insane - something like thousands of lines of comments. This is critical and must be addressed. Iteration #3 already ruled comments "concise, product only", but a bare "concise" is a wish: it gives the reviewer no bar to check against and carries no enforcement.

### Solution

Give the rule a bar and teeth, using machinery the recipe already has:

- The bar: a comment earns its place only by saying what the code cannot - the why, a constraint, a non-obvious consequence. A comment that narrates or restates the code is a defect, not a style preference.
- The teeth: comment bloat becomes the one defect class seeded into the defect-class register at adoption, already promoted - its preventive line rides in every code dispatch from day one, and a reviewer treats a sighting as a defect, never a banked cosmetic.

## 4. Agents invent infrastructure that already exists

On subagent isolation: the agent built its own isolation workflow (port claiming and the like) instead of taking an industry-standard open-source solution - and that invention cost many hours of development and debugging. The lesson generalises beyond isolation: agents must stop inventing what already exists. When an established dev tool for the job is out there, just take it and use it. (No contradiction with iteration #3's "the resources allocation (e.g. ports) works great for the subagents, perfectly": the allocation discipline is right - what was wasteful is that the mechanism under it was built by hand.)

### Solution

A global hard rule: dev infrastructure - isolation, port allocation, process management, test orchestration and the like - is assembled from established industry-standard tools, never invented in-project. Building a custom mechanism is the last resort, taken only when no standard tool fits, and the choice lands in `decisions.md` naming the standard options rejected and why. (The mutex board is untouched by this: it is a coordination record for resources that cannot be duplicated, not an isolation mechanism.)
