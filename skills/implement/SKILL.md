---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
metadata:
  author: mattpocock
  version: "2026.12.31"
  source: Adapted from https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Before changing code, pick the **executor** (skip if named): load `agent-cast` to list external agents; if any are available, ask via the interactive question tool (fallback: numbered list) to choose yourself (default) or an exact external member ID — otherwise run locally. The **executor** owns implementation, debugging, and review fixes; verification, `code-review`, and git stay local.

Load `tdd` before changing behaviour.

- **Local:** follow `tdd`, run typechecking and single tests regularly, run the full suite at the end, and commit to the current branch.
- **External:**
  1. If uncommitted changes may be prerequisites, ask first. Agree test seams up front.
  2. Create a clean worktree from `HEAD` and delegate via `agent-cast` (write/work) to that exact member ID. Pass spec/tickets, `tdd` rules (or reference), and confirmed seams; require red-green evidence. The external agent edits files and runs tests only.
  3. Accept only when criteria are met, the diff is in scope, and local typecheck + full tests pass; then integrate into the current branch, commit, and remove the worktree. On failure, partial/unverified work, or a guardrail, keep the worktree and report without switching agents.

Run `code-review` locally on this session's commits. Apply any fixes through the same **Local / External** flow (a fresh worktree if external), committing fixes on top.
