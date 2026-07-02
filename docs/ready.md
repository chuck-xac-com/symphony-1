# Ready entry-state transition

`Ready` is the **entry state** for the orchestration workflow: the point at which
a ticket has been groomed enough that an agent (or human) can pick it up and begin
work without further clarification. This document defines what `Ready` means, the
bar a ticket must clear to enter it, and the transitions in and out of it.

## Position in the status map

```
Backlog ──▶ Ready ──▶ In Progress ──▶ Human Review ──▶ Merging ──▶ Done
              ▲             │                │                        
              │             ▼                ▼                        
              └────────── Rework ◀───────────┘                        
```

- **Backlog** — captured but not yet groomed; out of scope for active work.
- **Ready** — groomed and queued; the entry point into execution. *(this document)*
- **In Progress** — implementation actively underway.
- **Human Review** — PR attached and validated; awaiting human approval.
- **Merging** — approved; the `land` flow runs until the PR merges.
- **Rework** — reviewer requested changes; a full re-plan/implement pass follows.
- **Done** — terminal; no further action.

## What "Ready" guarantees

A ticket in `Ready` is one an agent can start on immediately. Before a ticket
enters `Ready`, it must satisfy the entry checklist:

- [ ] **Clear outcome** — the title and description state the desired end result,
      not just a symptom.
- [ ] **Named deliverable** — the concrete artifact is identified (e.g. a file,
      endpoint, migration, or PR).
- [ ] **Acceptance criteria** — testable conditions that define "done".
- [ ] **Validation plan** — any ticket-provided `Validation` / `Test Plan` /
      `Testing` section is present and executable; if none is required, that is
      stated explicitly.
- [ ] **Scope boundary** — what is in and out of scope is unambiguous, so
      out-of-scope discoveries become separate `Backlog` issues rather than scope
      creep.
- [ ] **No unresolved blockers** — required tools, auth, secrets, and
      dependencies are available (or the missing item is recorded as a blocker).

If any box is unchecked, the ticket belongs in `Backlog`, not `Ready`.

## Transition INTO Ready

- **From `Backlog`** — a human (or grooming pass) confirms the entry checklist
  above is satisfied and moves the ticket to `Ready`. Agents do not promote a
  ticket out of `Backlog` on their own.

`Ready` is intentionally the only supported entry point for automated execution.
A ticket should not jump straight from `Backlog` to `In Progress`; passing through
`Ready` is what asserts the grooming bar has been met.

## Transition OUT OF Ready

When an agent picks up a `Ready` ticket, it performs the entry-state transition in
this exact order:

1. **Move state** — `update_issue(..., state: "In Progress")`. Do this first so the
   ticket reflects active work before any analysis begins.
2. **Bootstrap the workpad** — find or create the single persistent
   `## Claude Workpad` comment (never a second one) and bring it up to date.
3. **Begin execution** — write the hierarchical plan, capture a reproduction
   signal, sync with `origin/main` via the `pull` skill, then implement.

Special case — **PR already attached to a `Ready` ticket**: treat the pickup as a
feedback/rework loop. Run the full PR feedback sweep (top-level comments, inline
review comments, and review states), address or explicitly push back on every
actionable comment, revalidate, and return the ticket to `Human Review`.

## Blocked at entry

If a `Ready` ticket cannot start because a **required non-GitHub tool or auth is
missing** and cannot be resolved in-session:

1. Record the blocker in the workpad: what is missing, why it blocks the required
   acceptance/validation, and the exact human action needed to unblock.
2. Move the ticket to `Human Review` with that concise blocker brief.

GitHub access is **not** a valid entry blocker by default — exhaust documented
fallback strategies (alternate remote/auth mode, continue publish/review flow)
before reporting any GitHub-related block.

## Invariants

- Exactly one `## Claude Workpad` comment per ticket serves as the source of truth.
- The issue body/description is never edited for planning or progress tracking.
- State advances only when the matching quality bar for the target state is met.
- Out-of-scope improvements become separate `Backlog` issues (with title,
  description, acceptance criteria, same-project assignment, a `related` link, and
  `blockedBy` when dependent) rather than expanding the current ticket.
