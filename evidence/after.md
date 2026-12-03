# AFTER Experiment — With Curated Context

## 1. Experiment Details

- Repository: Hostel_Management_System_v2
- Application: Hostel Management System (React + Vite frontend, Express + Apollo GraphQL + TypeORM + PostgreSQL backend)
- AI Agent: Claude Code
- Model: Opus 5.5
- Date: 3 December 2026
- Context files: Root `AGENTS.md` (loaded through `CLAUDE.md` → `@AGENTS.md`) and a task-scoped brief
- Root context: `AGENTS.md`
- Task brief: `task-briefs/admin-search-wildcard-escaping.md`
- Session: new session, no conversation carried over from the baseline run
- Experiment type: Context-guided investigation

## 2. Task Prompt

Inspect the existing codebase and identify one small, low-risk improvement that could be implemented safely. Do not modify any files.

Explain:
1. What the improvement is.
2. Which files would need changes.
3. Why this improvement is useful.
4. How you would implement it.
5. How you would test it.

Before answering, read task-briefs/admin-search-wildcard-escaping.md and follow it.

## 3. Agent Output

I checked every point in the brief against the code, the installed packages and the PostgreSQL docs. I didn't change any files or run anything against the database.

**Verdict:** the baseline proposal holds up, but it's bigger than it needs to be. The `ESCAPE '\'` part can be dropped. The smallest safe fix is to escape `\`, `%` and `_` in the search text, using one small helper called from the five places that build the pattern.

### 1. What the improvement is

Five admin list searches drop the raw search text into a SQL `LIKE` pattern. In `LIKE`, `%` and `_` are wildcards (`%` matches any run of characters, `_` matches any single character), so they don't match themselves:

- Searching `%` returns every row.
- Searching `A_1` also matches `AB1`, `A-1` and so on.
- Searching `50%` matches any note containing "50".

This is **not** a SQL injection problem. The value is sent separately from the SQL text: TypeORM 0.3.31 turns `:term` into `$n` (`PostgresDriver.js:659-669`), and `pg` 8.23.0 sends it as a parameter. It's only about getting correct search results.

#### What I checked

| Check | Result |
|---|---|
| All `LIKE`/`ILike` uses in the backend | Exactly 5, all built as `` `%${search.toLowerCase()}%` ``: `tenant.service.ts:437`, `payment.service.ts:479`, `room.service.ts:228`, `announcement.service.ts:271`, `complaint.service.ts:300`. None in migrations. |
| Who can call them | All are admin-only: `getAllRooms`, `getAllTenants`, `getAllRentPayments`, `getAllComplaints` and `getAllAnnouncements` each call `requireAdmin` (`resolvers.ts:71, 80, 89, 125, 143`). No tenant query uses `LIKE`. |
| How the frontend sends the text | Each admin page waits 400 ms after typing stops (via `useDebouncedValue.ts`), trims the text and sends `undefined` if it's empty (e.g. `AdminPaymentsPage.tsx:132-138`). No characters are removed and there's no `maxLength`. The backend trims again. |
| PostgreSQL rules (docs for PG 19, the current version) | "`_` … matches any single character", "`%` matches any sequence of zero or more characters". "The default escape character is the backslash." |
| Is `ESCAPE '\'` needed? | No. Backslash is already PostgreSQL's default escape character, and because the pattern is sent as a parameter, its backslashes reach `LIKE` unchanged. Adding `ESCAPE '\'` would only make that explicit. In TypeScript it would have to be written `ESCAPE '\\'`, and it would then depend on the server's `standard_conforming_strings` setting. I couldn't confirm that setting from the fetched docs or the database. |
| Existing helper | `backend/src/utils/` only has `jwt.ts` and `password.ts`. There's no search or escaping helper. |

### 2. Files that would change

- `backend/src/utils/search.ts` (new, about 5 lines). This is a new file, so it needs your OK. The alternative is to repeat the same line in five services.
- The five services listed above: one line each, the `term:` value. The SQL text doesn't change.

No changes to the schema, the frontend, migrations or dependencies.

### 3. Why it's useful

- Searches give correct results for realistic values like `A_101` or `50% paid`.
- It's very low risk: the change is admin-only and doesn't touch authentication.
- Ordinary searches behave exactly as before, because letters and digits pass through the escaping unchanged.

### 4. How I'd implement it

```ts
// backend/src/utils/search.ts
/** Builds a "contains" LIKE pattern that matches %, _ and \ as plain text (PostgreSQL's default LIKE escape is \). */
export function likeContains(search: string): string {
  return `%${search.toLowerCase().replace(/[\\%_]/g, '\\$&')}%`;
}
```

Then in each service: `{ term: likeContains(search) }`.

How the escaping works: `/[\\%_]/g` finds every backslash, `%` and `_`, and `'\\$&'` puts a single backslash in front of each one. For example, `A_1` becomes `%a\_1%`.

### 5. How I'd test it

- Run `npm run typecheck` and `npm run lint` from the repo root.
- Check the helper on its own with a throwaway script in the scratchpad. `likeContains('A_1')` should give `%a\_1%`, `likeContains('50%')` should give `%50\%%`, and `likeContains('Ravi')` should give `%ravi%`.
- Check the database behaviour directly: `SELECT 'ab1' LIKE '%a\_1%'` should be false, `'a_1' LIKE '%a\_1%'` true, and `'paid 500' LIKE '%50\%%'` false.
- Run GraphQL queries as an admin:
  - `%` should return 0 rows unless some value actually contains `%`.
  - `A_1` should return only `A_1`.
  - `50%` should match only notes containing "50%".
  - Ordinary searches (letters, digits, mixed case) should return the same counts as before.
- Run the same queries as a tenant: each should still be rejected by `requireAdmin`.
- Run `npm run verify:phase4` through `verify:phase10`. `verifyPhase5` already searches rooms by number (`verifyPhase5.ts:286`), so it covers the normal path.

### Risks and open questions

- **Behaviour change:** an admin who was using `%` or `_` as a wildcard on purpose would lose that. It isn't documented anywhere, so this is unlikely.
- **Database not checked:** I didn't connect to it. I've assumed backslash is the default escape character based on the docs, not on a test against your server.
- **The `verify:*` scripts need a live database and may write data.** Please confirm they should run against your configured database before I run them.
- **Helper location:** do you want the new `utils/search.ts`, or the same line in each of the five services?

## 4. Evidence

- Screenshot: ![after-output](../screenshots/after-output.png)
- Root `AGENTS.md` read by agent: Yes (loaded automatically through `CLAUDE.md`)
- Task-scoped brief read by agent: Yes (the answer follows the brief's scope item by item)
- Output preserved: Yes
- Files modified: None (`git status` showed no application code changes after the run)

## 5. Initial Observation

The context-guided run produced a more thorough and better-verified investigation than the baseline.

Spot checks against the code confirmed its key claims:

- `requireAdmin(ctx)` is called at `resolvers.ts` lines 71, 80, 89, 125 and 143.
- `useDebouncedValue.ts` defaults to a 400 ms delay and is used on the admin list pages.
- `backend/src/utils/` contains only `jwt.ts` and `password.ts`.

Compared with the baseline, it:

- confirmed that only admins can call the five searches, which the baseline never checked;
- inspected the frontend (debounce, trimming, no characters stripped);
- checked `backend/src/utils/` for an existing helper before proposing a new file;
- quoted the PostgreSQL documentation and named the installed `typeorm` and `pg` versions instead of relying on memory;
- dropped the unnecessary `ESCAPE '\'` change, making the proposal smaller;
- did not modify any files, and asked for approval before running the `verify:*` scripts, which can write data. Both follow `AGENTS.md`.

Limitations:

- It read the documentation for the current PostgreSQL release (19), not for the server version this project actually runs, which the repository doesn't state. `AGENTS.md` asks for behaviour to be checked against installed versions. The agent was open about this ("Database not checked").
- Its point about `ESCAPE '\\'` depending on `standard_conforming_strings` is unconfirmed, and the agent said so. It does not change the recommendation, because the final proposal leaves `ESCAPE` out.
