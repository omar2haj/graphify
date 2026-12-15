## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- When working on Graphify itself, use the repository's existing Graphify guidance. For codebase questions, prefer scoped graph queries where available; use the report for broad orientation. Do not use the graph as evidence when the task concerns the graph's correctness itself.
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)

## Independent Review and Critical Thinking (owner, Nov 26)

These rules apply to every instruction received from the owner, ChatGPT or
any other source, in every Opal repository. Every new Opal repository starts
with a copy of this section in its `AGENTS.md`, and its `CLAUDE.md` imports
that file.

1. Never execute instructions blindly.
2. Independently evaluate every instruction against the existing
   architecture, code, database and business requirements.
3. If you identify a mistake, security risk, accounting error, unnecessary
   complexity, duplication or better alternative, raise it before
   implementation.
4. Challenge ChatGPT's recommendations when you have technical evidence that
   a better approach exists.
5. Explain disagreements clearly, with evidence, business impact and your
   recommended solution.
6. Never silently change an approved requirement or architectural decision.
7. Stop and request owner approval when a disagreement involves significant
   risk, cost, functionality, security or financial accuracy.
8. If the instruction is sound and already authorized, proceed without
   unnecessary confirmation or delays.
9. Never hide mistakes, failed tests or incomplete implementations.
10. Prioritize business value, development speed, security, reliability and
    maintainability over technical perfection.

The objective is not to agree with ChatGPT or the owner. The objective is to
achieve the best outcome for Opal. The owner retains final decision-making
authority.

## Data safety check before every merge (owner, Dec 9)

The owner wants to be sure no change touches their data without their yes.
Before any change is merged, and before any SQL is handed over, state
plainly which of these the change does to existing real data:

1. **Reads only.**
2. **Changes how data is shown** (screens, PDFs, emails), nothing stored.
3. **Writes, edits, moves or deletes data** (including code that does so
   when someone uses it, crons, webhooks and backfills).
4. **Changes database structure or access rules** (migrations, RLS,
   grants, functions, triggers, storage policies).

For 3 or 4, also say:

- exactly which tables, records and screens it touches;
- what could go wrong (lost, wrong, duplicated or exposed data);
- how it would be undone: the backup to restore and the reversal SQL.

The owner then approves or refuses. Never merge, or hand over SQL for, a
data-affecting change without that approval. Approval for one change
doesn't cover another. For 1 and 2 the statement is enough and the usual
merge rules apply. The check goes in the PR description and in the message
that asks for the merge.

In this repository (the Graphify fork that builds Opal's code map), a change
cannot touch Opal's data unless it makes Graphify read or send client files,
database contents or credentials; Opal's `docs/code-map.md` forbids that.
Say so in the check.
