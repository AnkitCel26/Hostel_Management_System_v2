# Before vs After Comparison

Both runs used Claude Code with Opus 5.5 on 3 December 2026, with the same prompt, in separate sessions. Neither run modified any application files.

| Run | Context available |
|---|---|
| Before | None (no `AGENTS.md`, no `CLAUDE.md`, no task brief) |
| After | Root `AGENTS.md` (via `CLAUDE.md` → `@AGENTS.md`) and `task-briefs/admin-search-wildcard-escaping.md` |

## Before — Without Curated Context

**Correct diagnosis, but limited verification**

- Found the issue: five admin searches build a `LIKE` pattern from raw search text without escaping `%` and `_`.
- Named the correct five files and line numbers.
- Correctly noted that this is not a SQL injection risk.
- Did not check which roles can call each search.
- Did not inspect how the frontend sends the search text.
- Proposed a new `utils/search.ts` file without first checking for an existing helper.
- Described PostgreSQL's `LIKE`/`ESCAPE` behaviour from memory, without citing documentation or installed versions.
- Proposed adding `ESCAPE '\'` to every `LIKE`, which turned out to be unnecessary.
- Gave a detailed test plan, including running the `verify:*` scripts, without noting that they need a live database and may write data.

## After — With Curated Context

**Same diagnosis, verified end to end, and a smaller fix**

- Confirmed the same five `LIKE` uses, and that there are none in migrations.
- Confirmed that all five are admin-only, with references to the `requireAdmin` calls (`resolvers.ts:71, 80, 89, 125, 143`).
- Inspected the frontend: 400 ms debounce (`useDebouncedValue.ts`), trimming, no characters stripped, no `maxLength`.
- Checked `backend/src/utils/` for an existing helper before proposing a new file, and offered an alternative that needs no new file.
- Quoted the PostgreSQL documentation and named the installed `typeorm` (0.3.31) and `pg` (8.23.0) versions.
- Dropped the `ESCAPE '\'` change, making the proposal smaller.
- Asked for approval before running the `verify:*` scripts, because they can write data.
- Listed risks and open questions, including what it had *not* verified.

## Key Differences

| Evaluation area | Before | After |
|---|---|---|
| Problem identification | Correct | Correct |
| Files and line references | Correct | Correct, plus resolver and frontend references |
| Authorization check | Not checked | Verified admin-only |
| Frontend investigation | Missing | Included |
| Existing helper check | Not checked | Checked `utils/` first |
| Library / database behaviour | From memory | Cited docs and installed package versions |
| Size of proposed change | Helper + `ESCAPE` on every `LIKE` | Helper only (smaller) |
| Safety around data-writing scripts | Not mentioned | Asked for approval first |
| Stating uncertainty | Limited | Explicit "Risks and open questions" section |
| Files modified | None | None |

## What Caused the Difference

Each improvement maps to an instruction in the curated context:

| Improvement in the after run | Source |
|---|---|
| Checked roles (`requireAdmin`) | `AGENTS.md` §4 names `requireTenant`/`requireAdmin`; §3 says where they live; brief item 2 |
| Inspected the frontend | Brief item 3 |
| Checked `utils/` before a new file | `AGENTS.md` §3 ("Check here before creating a new helper"); brief item 6 |
| Cited docs and installed versions | `AGENTS.md` §5 ("Verify library and database behaviour against the installed versions and official documentation, not memory"); brief items 4–5 |
| Asked before running scripts | `AGENTS.md` §5 and §7 ("Wait for my approval before modifying files") |
| Made no code changes | `AGENTS.md` §5 ("Do not make code changes when asked only to investigate"); brief constraints |

## Overall Conclusion

Unlike a case where context fixes a wrong answer, here the baseline diagnosis was already correct. The curated context did not change *what* the agent found. It changed *how well the finding was verified* and *how small and safe the proposed change was*.

With `AGENTS.md` and the task brief, the agent checked authorization, the frontend and existing helpers, grounded its claims in documentation and installed versions, removed an unnecessary part of the fix, and asked before running scripts that could write data.

One limitation remained. The agent read the documentation for the latest PostgreSQL release rather than the version this project runs. The repository doesn't state its database version, so the context could not point it there. Adding the PostgreSQL version to `AGENTS.md` §2 would close that gap.

Some improvement may also come from the task brief alone, which explicitly listed several checks. The brief was written after the baseline run, so this comparison shows the effect of the combined context (`AGENTS.md` + brief), not `AGENTS.md` on its own.

**Result:** Same correct diagnosis, with stronger verification, a smaller proposed change, and safer handling of risky steps.

**Code safety:** No application code was modified during either experiment.
