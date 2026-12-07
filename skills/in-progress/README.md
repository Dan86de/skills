# In-progress skills

Beta.
Public on purpose, feedback wanted, not shipped in the Claude Code plugin and not listed in the top-level [README.md](../../README.md).

`scripts/link-skills.sh` still links these locally, because daily use is how they get good enough to promote.

Promoting one: `git mv` it into `engineering/` or `productivity/`, add it to that bucket's `README.md`, the top-level `README.md`, and `.claude-plugin/plugin.json`.

- [explore](./explore/SKILL.md) - map a topic as an interactive mind map that surfaces what you did not know to ask, grown branch by branch, rendered by a bundled zero-dependency script.
- [write-vision](./write-vision/SKILL.md) - mine a project's ADRs, manual and history into a vision that works as an accept/resist test, stress-test it with hypotheticals only you can answer, and write it to `spec/vision.md` once you approve.
- [interview](./interview/SKILL.md) - settle every decision behind a plan before it gets built, in rounds, ending in a decision record saved to `spec/features/<slug>/decisions.md`, with the design tree drawn as a page once it grows.
- [write-spec](./write-spec/SKILL.md) - turn a settled plan or decision record into a grounded spec, one document, written to `spec/features/<slug>/spec.md`.
- [write-slices](./write-slices/SKILL.md) - decompose a spec from `write-spec` into vertical slices with blocking edges and per-slice autonomy, one JSON file written to `spec/features/<slug>/slices.json`.
- [implement-slice](./implement-slice/SKILL.md) - build one ready slice from a `write-slices` file in a fresh conversation, prove it with the project's `verify` skill, and commit it to the spec's branch and draft PR.
- [run-feature](./run-feature/SKILL.md) - loop `implement-slice` headlessly in a dedicated worktree, one fresh harness session per slice, until every slice of a feature is committed and its PR is ready.
- [review-change](./review-change/SKILL.md) - review a change against the repo's own coding standards, its fit with the existing codebase and the project's vision in a fresh context, fix what is safe to fix in the working tree, and report the rest as a fixed-shape block.
- [prove-change](./prove-change/SKILL.md) - check a branch against its spec and attack its diff from contexts that did not write it, keeping a finding only when a test or driver a prover wrote fails at the branch `HEAD`.
- [pr-brief](./pr-brief/SKILL.md) - write a branch's PR body with a visual summary, harvested evidence and a one-way or two-way door call, list what to test by hand before merging, and put it on the PR with an `attention:` label that says whether to read, spot-check or skim.
- [codify](./codify/SKILL.md) - turn review comments you keep making into standards entries, one-way doors and checker rules, proposed for approval and written to the working tree.
- [make-verify](./make-verify/SKILL.md) - generate a project's `verify` skill, which starts the product, drives it the way a user does, and records whether each check passed, plus a feature map to drive it from.
- [recohere](./recohere/SKILL.md) - find where a codebase does one job more than one way, rank each by how much it slows change, and finish the migration you pick with a guard against regressions.
