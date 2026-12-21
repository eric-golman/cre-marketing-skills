---
name: scoping-to-implementation
description: Cap off a scoping project: map all work, settle conflicts, and turn every ticket into an agent-ready, sandbox-first draft before implementation starts.
---

# Scoping to implementation

Use at the end of a scoping project, when the decisions are mostly made and the work must become tickets that agents can run. Built from Eric's Dec 21, 2026 RevOps close-out and Matt Pocock's skills (to-spec, to-tickets, triage agent brief, implement-spec, wayfinder). Modify freely.

Output goes into the scoping repo as draft files on your own branch. The tracker (Linear) is changed only where the user asks: moving issues into projects is fine once asked; rewriting or closing tracker issues waits for the user's OK.

## Steps

1. **Readiness audit (read-only).** Read every open tracker issue under the in-scope initiatives. Rate each: Ready, Rewrite, Split, Decision, Human, Close, Conflict. Read full descriptions before rating; don't default old tickets to Rewrite.
2. **Find unfiled work.** Look for collaborators' draft tickets and plans in other branches or folders that never reached the tracker.
3. **Check against the latest decisions.** Compare every draft and plan row with the newest decision records. List each conflict: item, what it says, the decision it breaks, the fix.
4. **/to-spec, then /to-tickets.** One spec per outcome that lacks one; then thin vertical-slice tickets with blocking edges, one file per ticket.
5. **Grill open decisions.** Every ticket that needs a choice becomes a decision with a recommended option. Record answers in decisions/.
6. **Split anything too big.** A ticket that needs more than one agent session, more than 6 checks, or several systems becomes a parent with sub-tickets.
7. **Content doesn't block build.** Copy, design and other human content block switch-on, not building: build with placeholders, switched off; a separate ticket loads the real content.
8. **One map of all work.** Every tracker issue, draft and plan row, grouped by outcome (not initiative), with readiness, owner, wave. Find overlaps and conflicts and name the real seams (shared foundations to build first).
9. **Rewrite as drafts, not in the tracker.** Rewrites and splits of existing tracker issues go in the repo (rewrites/, splits/), one file per issue, naming the tracker ID. Duplicates fold into one draft. List suggested closes and open decisions separately.
10. **Sweep issues created since scoping began.** List open issues created after the scoping start date. For each: handled by planned work, factor in (changes a draft), or out of scope. Move unfiled ones into the right project and initiative, and list every move.
11. **Sandbox first.** Propose sandbox tickets: inventory the sandbox, match it to production, seed test records and phones, a database branch, and one promote-to-live ticket per outcome (copy switched off, before/after check, owner's go, switch on, one day of watch). The systems owner confirms which sandboxes and branches.
12. **Grade every draft.** Each non-parent ticket must have: Problem (current behavior), End state (desired behavior), Where to build, Blocked by, Out of scope, Undo, Status (ready-for-agent / needs-decision / parent), and testable checks. No stale file paths, no open question inside a ready ticket. Run a script that counts missing fields and oversize tickets; fix until zero.
13. **Agent rules file.** Write AGENT-RULES.md: sandbox first, the ready bar above, the implement-spec loop (one fresh agent per ticket on its own branch into one integration branch, code review, then promote), and the never-list (PII, secrets, policy changes, switching on outside promote).
14. **Hand off.** Commit and push to your branch, share the deliverables, and tell collaborators when the user says it's ready.

## Ticket file format

```
# NN: Title
**Spec:** or **Rewrites:** or **Parent:**
**Problem:**
**End state:**
**Where to build:**
**Out of scope:**
**Undo:**
**Blocked by:**
**Status:**
- [ ] testable check
```

## Rules

- Never customer PII (addresses, payment, government IDs, birth dates); counts and record IDs only. No secrets.
- Keep tickets simple: problem and end state first.
- Mark guesses as guesses; cite the source of each fact.
