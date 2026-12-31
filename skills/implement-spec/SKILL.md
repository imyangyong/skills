---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
metadata:
  author: mattpocock
  version: "2026.12.31"
  source: Adapted from https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

Before step 1, pick the **executor** once (skip if named): load `agent-cast` to list external agents; if any are available, ask via the interactive question tool (fallback: numbered list) to choose yourself (default) or an exact external member ID — otherwise run locally. Pass that exact member ID to every **implementer subagent**. The **executor** owns implementation, debugging, and review fixes; **exploration**, **merger**, verification, `code-review`, and git stay local.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** (with shell and skill access) per ticket, in its own clean worktree and branch. Each:
   - resets its worktree onto the integration branch if needed, and loads `tdd`;
   - derives target test seams from the spec/ticket (do not pause background tickets to ask the user), then builds locally with `tdd` **or** delegates via `agent-cast` (write/work) in that worktree to the exact member ID — passing context pointers, `tdd` rules (or reference), and target seams, requiring red-green evidence, with the external agent editing files and running tests only;
   - verifies scope, local tests, and typechecking, commits in its worktree, merges the integration branch tip, and re-verifies if the merge changed anything before reporting done;
   - marks the ticket **blocked** if criteria/verification fail or external work is partial, failed, or hit a guardrail — keeping its worktree and blocking only dependent tickets, without switching agents.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency. If any ticket ends **blocked** once no runnable frontier remains, stop before step 7 and report the blocked tickets with their preserved worktree paths to the user.

7. Once all tickets are complete, run typechecking and the full test suite on the integration branch, then call the Skill tool with `code-review` on it. Fix all raised issues in one fresh **implementer subagent**, merge its work into the integration branch, and re-verify on the integration branch.

8. If a draft PR exists, rewrite its body (keeping the closing references), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
