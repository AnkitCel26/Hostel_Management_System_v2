# BEFORE Experiment — Without Curated Context

## 1. Experiment Details

- Repository: Hostel_Management_System_v2
- Application: Hostel Management System (React + Vite frontend, Express + Apollo GraphQL + TypeORM + PostgreSQL backend)
- AI Agent: Claude Code   
- Model: Opus 5.5
- Date: 3 December 2026
- Context files: No AGENTS.md, no CLAUDE.md, no task brief (old AGENTS.md removed in commit b1de428)
- Experiment type: Baseline investigation

## 2. Task Prompt

Inspect the existing codebase and identify one small, low-risk improvement that could be implemented safely. Do not modify any files.

Explain:
1. What the improvement is.
2. Which files would need changes.
3. Why this improvement is useful.
4. How you would implement it.
5. How you would test it.

## 3. Agent Output

**Proposed improvement: treat `%` and `_` in admin search boxes as plain text**

### 1. What the improvement is

Five admin list endpoints build a SQL LIKE pattern straight from the search text. The payment service is one example (`payment.service.ts:478-481`):

```ts
queryBuilder.andWhere('(LOWER(tenant.name) LIKE :term OR ...)',
  { term: `%${search.toLowerCase()}%` });
```

The value is passed as a bound parameter, so this is not a SQL injection risk. The problem is that `%` and `_` are wildcards inside a LIKE pattern, and they aren't escaped. So:

- Searching `%` returns every row.
- Searching `A_1` matches `A11`, `AB1`, `A-1` and so on.
- Searching `50%` in payment notes matches any note that contains "50".

The fix is to escape `\`, `%` and `_` in the search text before wrapping it in `%…%`, and add `ESCAPE '\'` to each LIKE.

### 2. Files that would need changes

| File | Change |
|---|---|
| `backend/src/utils/search.ts` (new) | A small `likeContains(search)` helper |
| `payment.service.ts:479` | Use the helper and add ESCAPE |
| `complaint.service.ts:300` | Same |
| `tenant.service.ts:437` | Same |
| `room.service.ts:228` | Same |
| `announcement.service.ts:271` | Same |

No changes are needed to the GraphQL schema, the frontend or the database.

### 3. Why it's useful

- **Correct results:** room numbers like `A_101` and notes like `50% paid` are realistic in a hostel app. Right now, searching for them returns matches the admin didn't ask for.
- **Lower database cost:** a search of `%` or `_` currently turns into a scan that returns everything, then gets counted and paginated.
- **Low risk:** it only changes how search text is matched. It doesn't touch auth, writes or data. Normal searches with letters and digits behave exactly as before.
- **One shared helper:** the same logic is currently copied into five services. One place to fix and test means they can't drift apart.

### 4. How I'd implement it

```ts
// backend/src/utils/search.ts
/** Builds a case-insensitive "contains" LIKE pattern whose wildcards are literal.
 *  Use with: LIKE :term ESCAPE '\' */
export function likeContains(search: string): string {
  const escaped = search.toLowerCase().replace(/[\\%_]/g, (ch) => `\\${ch}`);
  return `%${escaped}%`;
}
```

In each of the five services:

```ts
queryBuilder.andWhere(
  "(LOWER(tenant.name) LIKE :term ESCAPE '\\' OR LOWER(user.email) LIKE :term ESCAPE '\\' OR ...)",
  { term: likeContains(search) }
);
```

Notes:

- Postgres already treats `\` as the default LIKE escape character. Still, writing `ESCAPE '\'` makes the intent explicit and doesn't depend on that default. In a TypeScript string literal it is written `'\\'`.
- The `search.trim()` / empty-string checks around each call stay as they are.
- This is a mechanical change with no behaviour change for ordinary input.

### 5. How I'd test it

The backend has no unit-test runner yet (`"test": "echo \"No tests yet\""`). Its existing pattern is integration scripts in `backend/src/scripts/verifyPhaseN.ts` that run GraphQL operations against a real database. So:

- **Static checks:** `npm run typecheck` and `npm run lint` from the repo root.
- **Helper check:** a quick ts-node assertion script, or a few asserts at the top of a verify script:
  - `likeContains('abc')` → `'%abc%'`
  - `likeContains('50%')` → `'%50\\%%'`
  - `likeContains('a_1')` → `'%a\\_1%'`
  - `likeContains('c:\\x')` → `'%c:\\\\x%'`
- **Integration check:** extend an existing verify script (for example `verifyPhase7.ts` or the rooms phase). Seed rooms `A_1` and `AB1`, then assert:
  - searching `A_1` returns only `A_1` (today it returns both)
  - searching `%` returns no rows
  - searching `ab` still returns `AB1`, so case-insensitive matching is unchanged
- **Regression check:** run all the existing `npm run verify:phase4` … `verify:phase10` scripts and confirm they still pass.
- **Manual check:** in the admin UI, type `%` into the search box on the Rooms, Tenants, Payments, Complaints and Announcements pages and confirm the list no longer shows everything.

No files were changed.

## 4. Evidence

- Screenshot: ![before-output](../screenshots/before-output.png)
- Output preserved: Yes

## 5. Initial Observation

The agent identified that five admin search queries build a LIKE pattern from raw search text without escaping the `%` and `_` wildcards.

The claim was checked against the code by searching the backend for LIKE usage. There are exactly five such queries, at the lines the agent named:

- `tenant.service.ts:437`
- `payment.service.ts:479`
- `room.service.ts:228`
- `announcement.service.ts:271`
- `complaint.service.ts:300`

The diagnosis appears correct. However, the baseline did not:

- confirm which roles can call each search (admin-only vs tenant),
- check how the frontend sends the search text,
- check for an existing utility before proposing a new file,
- verify PostgreSQL's LIKE/ESCAPE behaviour against documentation rather than memory.

This baseline establishes the initial agent response against which the context-guided experiment will be compared.
