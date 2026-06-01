---
name: distill
description: Re-implement a feature from a source branch into a clean, reviewable commit sequence. Use when user says "distill", wants to clean up a prototype branch, needs to rewrite messy commits for review, or wants to turn a working spike into production-ready code.
---

# Distill

Re-implement a working feature as a clean, reviewable commit sequence. The source branch is the reference implementation; the destination branch is where you rebuild it from scratch, commit by commit.

When exploring the codebase, use the project's domain glossary and respect ADRs in the area you're touching.

## Setup

Before any analysis, establish the two-worktree context:

- [ ] Confirm the **source worktree** path with the user (where the working prototype lives)
- [ ] Confirm you are in the **destination worktree** (where the clean re-implementation will land)
- [ ] Identify the common ancestor commit between both worktrees
- [ ] Verify the source branch builds and passes tests — you are distilling working code, not debugging

The source worktree is **read-only**. You may run non-destructive commands (`git log`, `git diff`, `cat`) to understand it. Do not modify it.

## Phase 1 — Understand the feature

Read the source branch, not just the final state. Diffs reveal intent that the final code obscures.

Produce a written summary covering:

1. **What changed** — every file touched, categorized by purpose (new capability, refactor, config, test)
2. **Why it changed** — the user-facing behavior each change enables
3. **What's accidental** — shortcuts, dead ends, leftover debugging, code that was added then partially reverted
4. **What's load-bearing** — subtle fixes, edge case handling, or ordering dependencies that look incidental but aren't

Show the summary to the user. They know which "accidental" things are actually intentional. **Do not proceed until they confirm.**

## Phase 2 — Design the commit sequence

The goal is a sequence of commits that a reviewer can read top-to-bottom and understand the feature incrementally. Each commit should be a self-contained, buildable, testable step.

Use `/grill-with-docs` to stress-test your plan if the feature touches domain concepts.

Principles for splitting:

- **Vertical, not horizontal.** Each commit delivers one coherent idea — infrastructure, then the feature that uses it, then the tests that verify it. Not "all models, then all views, then all tests."
- **Reviewable size.** Aim for commits a reviewer can hold in their head. There is no hard line count — a 300-line commit that adds one API endpoint with tests is fine; a 150-line commit that touches six unrelated files is not.
- **No forward references.** A commit should never introduce code that only makes sense in light of a later commit. Each commit stands on its own.
- **Preserve buildability.** Every commit must compile and pass existing tests. If a commit adds a function, either that commit also adds its caller, or the function is used in the same commit where it's introduced.

Produce the plan using the format in [PLAN-FORMAT.md](./PLAN-FORMAT.md). **Get user approval before proceeding.**

### Anti-patterns

- **Mirroring the source history.** The source commits reflect how the feature was *discovered*, not how it should be *explained*. You are writing the textbook, not the lab notebook.
- **One giant commit.** Defeats the purpose. If you can't find natural splits, the feature's architecture needs rethinking — raise this with the user.
- **Cosmetic-only commits.** A commit that only renames or reformats, with no behavioral content, is noise. Fold cosmetic changes into the commit where the relevant code is introduced.
- **Speculative improvement.** You are distilling what exists, not redesigning. If you spot a real architectural problem, note it for the user — don't silently fix it.

## Phase 3 — Execute

For each commit in the plan:

1. **Read the source.** Pull implementation details from the source worktree, not from memory or the plan.
2. **Write the code.** Implement the commit's scope in the destination worktree. Improve structure, naming, and clarity — but do not change behavior.
3. **Verify.** The build passes. Existing tests pass. Any new tests in this commit pass.
4. **Self-review.** Before committing, diff the destination against what you expect. Check the per-commit checklist below.
5. **Commit.** Clear, descriptive commit message — what this commit adds and why a reviewer should care.

If the re-implementation requires a behavioral change from the source (different API shape, removed edge case, new dependency), **stop and ask the user**. Do not silently diverge.

### Per-commit checklist

```
[ ] Commit compiles and all tests pass
[ ] Commit is self-contained — no forward references to later commits
[ ] No dead code, debugging artifacts, or TODOs carried from source
[ ] Naming and structure are clean — not just copied from source
[ ] Behavioral parity with source is preserved (or divergence is approved)
[ ] Commit message explains the "what" and "why" for a reviewer
```

## Phase 4 — Verify behavioral parity

After all commits land, verify the destination matches the source:

- [ ] Run the full test suite in the destination worktree
- [ ] Diff the final state of the destination against the source — every difference should be an intentional improvement, not a missed behavior
- [ ] If the feature has UI, run it and compare side-by-side
- [ ] If the feature has an API, run the same requests against both and diff responses

Document every intentional divergence and the reason for it.

## Phase 5 — Report

Generate a `distillation-report.html` using the format in [REPORT-FORMAT.md](./REPORT-FORMAT.md). This is the artifact that proves the distillation was thorough — it should convince a reviewer that nothing was lost and everything was improved.
