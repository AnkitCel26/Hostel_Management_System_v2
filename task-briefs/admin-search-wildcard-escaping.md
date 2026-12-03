# Task Brief: Admin Search — LIKE Wildcard Escaping

## Objective

Investigate how the admin list searches build SQL `LIKE` patterns in the
backend services, and whether `%` and `_` typed into a search box should be
matched as plain characters.

## Background

The baseline investigation reported that five services build the search
pattern as `%${search.toLowerCase()}%` without escaping `%`, `_` or `\`:

- `backend/src/graphql/services/tenant.service.ts:437`
- `backend/src/graphql/services/payment.service.ts:479`
- `backend/src/graphql/services/room.service.ts:228`
- `backend/src/graphql/services/announcement.service.ts:271`
- `backend/src/graphql/services/complaint.service.ts:300`

It proposed a shared `likeContains()` helper in `backend/src/utils/` and adding
`ESCAPE '\'` to every `LIKE`.

This is a proposal to verify, not an approved change.

## Investigation Scope

1. Search the whole backend for every `LIKE` / `ILike` usage and confirm
   whether there are exactly five.
2. For each one, find the GraphQL query that calls it and confirm which role
   can call it (`requireAdmin` / `requireTenant`).
3. Check how the frontend sends the search text (trimmed, debounced,
   characters stripped).
4. Confirm the wildcard behaviour against PostgreSQL's `LIKE` rules and the
   installed `pg` and `typeorm` versions, not from memory.
5. Check whether `ESCAPE '\'` is required or already the Postgres default, and
   how the backslash must be written inside a TypeScript string.
6. Check `backend/src/utils/` for an existing helper before proposing a new
   file.
7. Decide whether the change is worth making, and its smallest safe form.

## Validation Criteria

Explain how to confirm that:

- Searching `%` no longer returns every row.
- Searching `A_1` returns only `A_1`, not `AB1`.
- Searching `50%` matches only notes containing "50%".
- Ordinary searches (letters, digits, mixed case) behave exactly as before.
- Admin-only and tenant-only access is unchanged.
- `npm run typecheck` and `npm run lint` pass, and the existing
  `verify:phase*` scripts still pass.

## Constraints

- Do not modify any files.
- Do not install dependencies.
- Do not create or change migrations.
- Do not commit or push.
- State uncertainty instead of guessing.

## Deliverables

1. Findings
2. Relevant files and code references (`file:line`)
3. Verified root cause, if any
4. Recommended minimal change
5. Validation plan
6. Risks and open questions
