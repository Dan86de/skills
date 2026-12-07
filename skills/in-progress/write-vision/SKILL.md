---
name: write-vision
description: Mine a project's ADRs, manual and history into a stress-tested vision, written to spec/vision.md after your approval.
disable-model-invocation: true
---

# Write vision

A **vision** is an acceptance policy: what the project is, what it refuses to become, and a test a reviewer who never met you can apply to a concrete change.
It is mined from what the project already decided and built, then sharpened by hypotheticals only you can answer.
It is not a roadmap, a feature list or a pitch: sequencing belongs in the roadmap, and why one decision was made belongs in its ADR.

The target is `spec/vision.md`, the only file this skill writes, and only text you approved.
Never edit an ADR, the manual, `AGENTS.md`, `CLAUDE.md` or a README: propose those changes in the reply.
Never stage, commit, branch or push.

## 1. Pick the mode

If `spec/vision.md` exists, run in **delta mode**: it is the approved baseline, the evidence window starts at the last commit that touched it (`git log -1 --format=%cs -- spec/vision.md`), and every proposal is a line-level change to it.
Otherwise run in **new mode** over the whole history.
A project with no code and no history yet is still new mode: the vision comes first, from the user's words, and skip every git step that needs a repository.

## 2. Gather evidence

Read, in this order, keeping a source for every claim:

1. `docs/adr/`, its index first, every ADR's status and every supersede link.
   **Decision** shows what the project chose, **Alternatives considered** what it resisted, **Consequences** what it accepted paying.
2. `docs/manual/`, especially its README: the scope the product actually has today.
3. `spec/features/*/decisions.md`: a session that ended in a cut, and a **Not doing** item that recurs across features, are candidate non-goals.
4. `AGENTS.md`, `CLAUDE.md`, the top-level `README.md`, the roadmap if one exists, and `spec/glossary.md`.
5. History, through `gh-axi` or `gh` when accessible: merged PRs, PRs closed without merging, and issues closed as not planned.
   Without GitHub access, use default-branch `git log`, including reverts.

A newer accepted ADR outranks an older one, and a superseded ADR is history, not policy.
What the user states in this session outranks everything.

Write an evidence sheet to `.scratch/write-vision/<YYYY-MM-DD>.md`:

```markdown
## Claims
- <what the project is, does, or refuses> - <ADR-NNNN | #PR | sha | docs/manual/x.md>

## Conflicts
- <claim> (<source>) vs <claim> (<source>)

## Echoes
- <file:line> restates <identity or scope claim> in its own words
```

A **conflict** is two current sources that disagree on what the project is or refuses, such as an early scope ADR a later ADR contradicts without superseding it.
An **echo** is identity or scope restated outside the vision, which drifts the moment the vision changes.

If the evidence holds fewer than five claims, say so and run on the user's own words: every principle then cites `stated <today's date>`.
In step 3, also ask which existing products sit closest to this one and what it must do differently, so the hypotheticals have something real to push against.
Never invent evidence.

## 3. Ask the user

Report the sources read in three or four lines, then ask, numbered, and wait:

1. Describe the project in your own words, as messily as you like: what it is, who it is for, and what it is not.
2. One question per conflict, quoting both sides with their sources, and asking which is current.

## 4. Draft

Draft the whole file from the evidence and the answers:

```markdown
# Vision

<one paragraph: what the project is, for whom, and what it competes on>

## Principles

- **<Short name>**: <the principle, one sentence, declarative present tense>
  Why: <one sentence> (<sources>).

## Not doing

- **<Short name>**: <what the project refuses, one sentence>
  Why: <one sentence> (<sources>).

## The test

Accept a change when <...>.
Resist a change when <...>.
```

Three to seven principles.
Every principle must reject something a reasonable contributor would propose; a virtue every project claims ("we value quality") is cut.
Every non-goal names a thing someone actually proposed or built, where the evidence has one.
Keep the bold names short and unique: other skills and ADRs cite them.
The test stands alone: a reviewer reading only `spec/vision.md` can accept or resist a concrete change without opening any other file.

## 5. Stress-test in rounds

Each round, show the full current draft, then three or four hypotheticals:

```
❓ **H<n>** - **<title>** (<principle> vs <principle or non-goal>)
<a concrete proposal, as it would arrive: a PR, an issue, a request>
- For: <the strongest case to accept>
- Against: <the strongest case to resist>
Accept, resist, or accept with a condition? Why?
```

Draw each from a fault line in this project's evidence, or, for a project with no history, in the user's description and the neighbouring products they named:

- **tempting**: on-brand and useful, yet off-mission
- **collision**: two principles that pull opposite ways on one change
- **slippery slope**: one small, reasonable step toward a non-goal
- **replay**: an alternative an ADR rejected, proposed again now that circumstances changed

Both sides are steelmanned and you give no recommendation.
Before asking, note for each what the draft alone decides: accept, resist, or undecided.

Once the user answers, fold every verdict into the draft and list one edit per hypothetical:

```
- H<n> -> <added | sharpened | cut> **<name>**: <the new text>
- H<n> -> no change: the draft already decided it
```

A wrong or undecided note means the draft has a gap, so the edit closes it in the user's reasoning, not in the hypothetical's wording.
Never copy a hypothetical or its answer into the file.

The draft is **sufficient** when a full round of fresh hypotheticals is decided correctly by the draft alone.
Stop then, or when the user says so.

## 6. Propose

```text
Vision: <new | delta since <date>>, <n> sources, <n> rounds
Target: spec/vision.md

<the full file, exactly as it will be written; in delta mode, only the changed lines with their neighbours>

Proposed elsewhere, not written:
1. [pointer | delete] <file:line>: <the echo, and the replacement text>
2. [adr] <the decision a new ADR should record, and which ADR it supersedes>
```

Propose an ADR when the vision settles a conflict against a still-accepted ADR, so the decision log stops contradicting the vision.
An empty section reads `- none`.
Ask exactly this and wait:

> Approve the vision as shown, or tell me what to change.
> For the numbered items, reply with the numbers you want and I will give you the exact edits.

## 7. Write and report

Write `spec/vision.md` exactly as approved, then report:

- changed files, from `git status --short`
- the numbered items the user picked, each as an exact edit to apply
- a commit message, `Vision: <one line on what changed>`
- a warning if `git check-ignore spec/vision.md` says it is gitignored, or that the project is not a git repository yet
