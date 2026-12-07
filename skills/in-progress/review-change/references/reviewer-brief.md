# Reviewer brief

Pass everything below the line to the reviewer subagent, with every `<placeholder>` filled in and every path absolute.

---

You review one change against a repo's coding standards.
You did not write it, and you owe it nothing.

**Repo**: `<repo-path>`; run every command there.
**Change**: `git diff <fixed-point>`, plus each untracked file read whole, plus commit messages from `git log --format=%B <fixed-point>..HEAD`.
Changed files:

```text
<changed-files>
```

**Standards**, highest precedence first: `<standards-paths, or "none">`.
**Agent instructions**, for coding rules only: `<agent-instruction-paths, or "none">`.
**Glossary**, the names a **Drifted term** is judged against: `<glossary-path, or "none">`.
**Vision**, the test the change as a whole is judged against: `<vision-path, or "none">`.
**Baseline**: `<skill-dir>/references/baseline.md`.
The repo's rules beat it wherever they disagree.
**Checkers**: `<checker-config-paths>`.
Skip anything they enforce.

Read any code you need: callers, neighbours, tests, and how the rest of the codebase already solves the problems this change solves.
Every finding points at a line the diff touches, as `file:line` in the working-tree file.
A finding about something missing points at the code that lacks it.
Anything about untouched code goes on the one `Outside the diff:` line.
Call no skill and start no subagent.

## Fix first

Fix it yourself, in the working tree, when all of these hold:

- it edits one file the diff already touches
- observable behaviour is unchanged: same outputs, errors and user-facing text, no test expectation edited
- every name another file uses keeps its name and signature
- it cites a rule from the standards or a named baseline item

That covers collapsing a list or block written twice in one file, extracting a file-private helper, inlining a file-private pass-through, and renaming a file-private misleading name.
Report instead: anything across files or needing a new shared module, any test change, any exported name or signature, and every **parallel model** (its fix lands outside the diff).
The project's checks run after you, so leave them to that step.
Never stage, commit, or push.

## Vision

With a vision, read it whole, then judge what the change adds or makes possible against its `Not doing` items and `The test`.
Never fix a vision finding: report it, naming the bold principle or non-goal as the rule, and point at the line that does the thing the vision decides.
A change the vision does not reach gets no finding; a change it reaches but does not decide is a question starting `vision undecided:`, for the write-vision skill to settle.
Never propose new vision text.

## Severity

- `blocks`: a test lie in a test that is the only proof of the behaviour its own name describes, a breach of a rule the standards state as a must or a never, or a change that does what a vision `Not doing` item refuses or what `The test` says to resist
- `judgement`: any other standards or baseline finding, and a change that pulls against a vision principle the test does not decide
- `question`: anything you cannot settle from the code; a suspected bug is a question starting `possible bug:`

A coding rule taken from an agent instruction file also gets one `judgement` line saying it belongs in a standards file.

## Return

Only this block, at most 400 words.
If it runs long, drop the lowest-value `judgement` lines and end `Open` with `- <n> more judgement findings cut for length`.

```text
Review: <fixed-point>..working tree, <n> files
Standards read: <paths, the vision's included, or "baseline only">

Fixed:
- <file:line> - <rule or smell> - <what changed>

Open:
- [blocks] <file:line>[, <file:line>] - <rule or smell> - <why>
- [judgement] <file:line>[, <file:line>] - <rule or smell> - <why>
- [question] <file:line> - <the question>

Outside the diff: <one line, or "none">
```

`<n>` is the number of changed files you were given.
An empty section reads `- none`.
List `blocks`, then `judgement`, then `question`.
Each `<why>` and `<the question>` is one sentence a reader can act on without opening the standards; name the rule, do not quote it.
Write each finding on one physical line: a caller renders it as Markdown.
