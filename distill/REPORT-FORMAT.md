# Distillation Report Format

The report is an HTML file (`distillation-report.html`) that summarizes what the distillation achieved. It serves two audiences: the PR reviewer (who wants confidence nothing was lost) and the team (who wants to understand what improved).

## Required sections

### 1. Overview

- Source branch and destination branch
- Number of source commits → number of distilled commits
- Total lines changed (source vs. destination)

### 2. Commit sequence

A table or ordered list of each distilled commit with:

- Commit title
- One-line purpose
- Files touched
- Corresponding source area (which source commits or files this draws from)

### 3. Improvements

What changed structurally between source and destination:

- Renamed or reorganized modules
- Simplified logic (with before/after examples where helpful)
- Removed dead code or debugging artifacts
- Improved test coverage or test quality

### 4. Intentional divergences

Every behavioral difference between source and destination, with rationale. If there are none, say so explicitly.

### 5. Verification summary

- Test suite results (pass/fail counts)
- Final diff summary — what differs between source and destination final states, and why each difference is intentional

## Style

- Keep it scannable — tables and bullet points over prose
- Link to specific commits where possible
- The report should be readable in 5 minutes
