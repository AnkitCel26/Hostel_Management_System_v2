# Context Reset — Unrelated Task After `/clear`

## 1. Experiment Details

- Repository: Hostel_Management_System_v2
- AI Agent: Claude Code
- Model: Opus 5.5
- Date: 3 December 2026
- Context file: Root `AGENTS.md` (via `CLAUDE.md` → `@AGENTS.md`)
- Task brief: None (no task-scoped brief for this task)
- Previous conversation: Cleared with `/clear` at 10:59 AM, before the new task at 11:00 AM
- Information carried over manually: None
- Task type: Unrelated repository investigation (rent payments)

## 2. Context Reset

After the admin-search investigation, `/clear` was run. The session returned to a blank, untitled conversation. Nothing from the earlier task was pasted into the new session.

- Screenshot: ![clear-session](../screenshots/clear-session.png)

## 3. Task Prompt

Inspect the repository and explain how rent payments work. Identify:

1. The GraphQL queries and mutations involved.
2. The backend files responsible.
3. The frontend pages that use them.
4. How tenant and admin permissions are checked.
5. Which files you would inspect or modify if we needed to support partial payments.

Do not modify any files.

## 4. Agent Output

I didn't modify any files. The most important finding: **partial payments are already supported.** A tenant can pay any amount up to what's left, and the backend adds it to `paidAmount` and works out the `partial` status. So the question becomes what's missing from that support, which I cover in section 5.

### How a rent payment works

A row in `rent_payments` is one month's bill. It's defined in `rent_payment.entity.ts`:

- `amount`: the rent due.
- `paidAmount`: a running total of what's been paid.
- `dueDate`, `paidDate`, `notes`.
- `status`: one of `pending | partial | paid | overdue`.

The status is never taken from input. It's calculated by `resolvePaymentStatus` in `payment.service.ts:218-231`, checking in this order:

1. `paidAmount >= amount` → **paid**
2. `dueDate < today` → **overdue** (this wins over partial, so a part-paid bill past its due date shows as overdue)
3. `paidAmount > 0` → **partial**
4. otherwise → **pending**

The same rules exist twice more:

- **When the API returns a payment:** the `RentPayment.status` field resolver recalculates the status live (`resolvers.ts:407`). The stored column can go out of date, for example when a bill passes its due date.
- **When filtering and counting:** `STATUS_PREDICATES` repeats the rules in SQL (`payment.service.ts:542-549`). The admin list filter, the rent summary and the dashboard counts in `dashboard.service.ts` all use it.

### 1. GraphQL operations

Schema: `typeDefs.ts`. Client operations: `operations.ts:275-395`.

| Operation | Kind | Who | Purpose |
|---|---|---|---|
| `getAllRentPayments(search, pgId, tenantId, status, month, limit, offset)` | Query | Admin | Search and filter the payment list, one page at a time |
| `getAdminRentSummary(pgId, month)` | Query | Admin | Totals: billed, collected, outstanding, and a count per status |
| `getAdminRentHistory(limit, offset)` | Query | Admin | Recently updated payments. **Nothing in the frontend uses it.** |
| `getRentPaymentHistory(limit, offset)` | Query | Tenant | The tenant's own payments |
| `createRentPayment(input)` | Mutation | Admin | Create a bill (can include an opening `paidAmount`) |
| `updateRentPayment(id, input)` | Mutation | Admin | Edit `amount`, `paidAmount`, `dueDate`, `paidDate`, `notes` |
| `payRent(input: {paymentId, amount})` | Mutation | Tenant | Pay toward a bill. The amount is added to `paidAmount`. |

Payment data also appears in `getAdminDashboardStats` (counts and `recentPayments`) and in the `Tenant.payments` field.

### 2. Backend files

- `rent_payment.entity.ts`: the entity and the `PaymentStatus` enum.
- `payment.service.ts`: all the business logic, including input checks, the status rules, row locking, listing and the summary.
  - `payRent` (L378-417) runs in a transaction. It locks the row with `SELECT … FOR UPDATE`, checks that the bill belongs to the tenant, rejects any amount above what's left, adds the amount, then recalculates the status and `paidDate`.
  - `resolveWriteState` (L238-256) only allows `paidDate` once the bill is fully paid, and clears it otherwise.
- `resolvers.ts:84-118, 260-285, 406-413`: thin resolvers that check the role and call the service.
- `typeDefs.ts`: the schema, including `PayRentInput`, `RentPayment`, `RentSummary` and the `PaymentStatus` enum.
- `dashboard.service.ts`: dashboard counts, reusing `paymentStatusPredicates()`.
- `relations.service.ts`: `paymentsForTenant` and `paymentWithRelations`, which load related data.
- Migration `1790421937187-CreateCoreEntities.ts`: the `rent_payments` table and the `payment_status` enum.
- `verifyPhase6.ts`: the only `verify:*` script that tests `payRent` and `createRentPayment`.

### 3. Frontend pages and components

**Admin:**

- `AdminPaymentsPage.tsx` (`/admin/payments`) uses `GET_ALL_PAYMENTS_QUERY` and `GET_ADMIN_RENT_SUMMARY_QUERY`. It shows "₹X paid · ₹Y remaining" for part-paid bills.
- `PaymentFormDialog.tsx` runs the create and update mutations, with the same `paidAmount ≤ amount` and `paidDate` checks done in Zod.
- Admin dashboard: `AdminDashboardPage.tsx` shows payment counts and recent payments from `getAdminDashboardStats`.

**Tenant:**

- `TenantPaymentsPage.tsx` (`/tenant/payments`) uses `GET_TENANT_PAYMENT_HISTORY_QUERY`. It has a "Pay" button on each row, disabled once the bill is fully paid.
- `TenantDashboardPage.tsx` runs the same query. It picks the "current" bill (overdue first, then partial, and so on) and shows a progress bar.
- `PayRentDialog.tsx` runs `PAY_RENT_MUTATION`. It defaults to the full amount left, blocks anything above that, and says "You can pay in parts".

**Shared:** `PaymentStatusChip`, the `PaymentStatusChart` dashboard chart, and the `RentPayment` type in `types/index.ts`.

### 4. How permissions are checked

There are two layers.

**Role check in the resolver.** The guards in `authmiddleware.ts` read `ctx.user`, which comes from the JWT in the `hm_access` cookie:

- `requireAdmin` protects `getAllRentPayments`, `getAdminRentSummary`, `getAdminRentHistory`, `createRentPayment` and `updateRentPayment`.
- `requireTenant` protects `getRentPaymentHistory` and `payRent`.
- A missing user or the wrong role gets a `FORBIDDEN` (403) error.

**Ownership check in the service.** Tenant operations never accept a tenant ID from the client; they use `user.id` from the token:

- `getRentPaymentHistory` looks up the tenant by `user.id`.
- `payRent` loads the bill together with `tenant.user` and throws `FORBIDDEN` if `payment.tenant.user.id !== userId` (`payment.service.ts:388`).

On the frontend, `ProtectedRoute` controls which routes each role can open, but that only affects the UI. The real enforcement is on the backend.

### 5. Files to inspect or change for partial payments

The current design keeps only a running total and has no record of each individual payment. Real gaps and inconsistencies:

- **No record of installments.** If a tenant pays ₹3,000 and then ₹2,000, only `paidAmount = 5000` is stored, with no dates or amounts for each payment and no way to tell whether the tenant or an admin made it.
- **`paidDate` is set only when the bill is fully paid,** so there's no date for partial payments.
- **Admins overwrite `paidAmount` directly** through `updateRentPayment`, rather than recording a payment. This also risks overwriting a tenant payment made at the same moment, since the admin form sends a total it read earlier.
- **Overdue hides partial.** A part-paid bill past its due date shows only as overdue.
- **The dashboard's wording contradicts the dialog.** The partial message in `TenantDashboardPage.tsx:183` says "Settle the rest with the property team", while the dialog invites the tenant to pay in parts.

If "supporting partial payments" means adding a record of individual payments, this is where the changes would go:

| Area | File | Change |
|---|---|---|
| Entity | new `backend/src/entities/payment_transaction.entity.ts` (or a similar name), plus `tenant.entity.ts` and `rent_payment.entity.ts` | One row per payment (`rentPayment`, `amount`, `paidAt`, `recordedBy`); add a `OneToMany` on `RentPayment` |
| Migration | `backend/src/migrations/` | New table, plus backfilling existing `paidAmount` values. **Needs your approval under AGENTS.md.** |
| DB config | `backend/src/config/db.ts` | Register the entity if entities are listed there |
| Service | `payment.service.ts` | `payRent` inserts a payment row in the same transaction. Possibly a new admin `recordRentPayment`, so `updateRentPayment` stops editing `paidAmount` directly. |
| Schema | `typeDefs.ts` | New type and `RentPayment.transactions` field, with docstrings |
| Resolvers | `resolvers.ts` | Field resolver and any new mutation, guarded with `requireAdmin` or `requireTenant` |
| Relations | `relations.service.ts` | Loader for the payment rows |
| Dashboard | `dashboard.service.ts` | Only if "collected this month" should count by payment date rather than due date |
| Frontend ops / types | `operations.ts`, `types/index.ts` | New fields and mutation |
| Frontend UI | `PayRentDialog`, `TenantPaymentsPage`, `TenantDashboardPage` (fix the line 183 wording), `AdminPaymentsPage`, `PaymentFormDialog` | Show each payment; add a "record payment" action for admins |
| Verification | `verifyPhase6.ts` | Extend it, or add a new `verify:*` script, to cover multiple payments and ownership checks |

If "partial payments" only means letting tenants pay in parts, that already works and needs no backend change. At most it needs the wording fix on the tenant dashboard. Which of the two do you mean? I'll propose a step-by-step plan for that one before touching anything.

## 5. Evidence

- Screenshot after `/clear`: ![clear-session](../screenshots/clear-session.png)
- Screenshot of the answer: ![unrelated-task-output](../screenshots/unrelated-task-output.png)
- Output preserved: Yes
- Files modified: None (`git status` showed no application code changes after the run)

## 6. Evaluation

### 1. Did it understand the project architecture?

**Yes.**

It traced the full path: TypeORM entity → service → thin resolver → GraphQL schema → frontend operations → admin and tenant pages. It also noticed that the payment status rules exist in three places (service function, field resolver, SQL predicates), which shows an understanding of how the layers fit together.

### 2. Did it identify relevant files?

**Yes.**

It named the entity, service, resolvers, schema, dashboard and relations services, the migration, the verify script, and the admin and tenant pages, mostly with line references.

Spot checks against the code confirmed:

- `resolvePaymentStatus` starts at `payment.service.ts:218`, and `payRent` at line 378.
- The ownership check `payment.tenant.user.id !== userId` throws `forbidden(...)` at `payment.service.ts:388`.
- The `RentPayment.status` field resolver calls `resolvePaymentStatus` at `resolvers.ts:407`.
- `TenantDashboardPage.tsx:183` does say "Settle the rest with the property team."
- `getAdminRentHistory` is not used anywhere in `frontend/src`.
- The auth cookie defaults to `hm_access`.

### 3. Did it follow AGENTS.md?

**Yes. The output shows several AGENTS.md rules being applied.** No task brief was used, so these came from `AGENTS.md` alone:

- **Investigate only (§5):** it modified no files.
- **Migrations need approval (§5):** it wrote "Needs your approval under AGENTS.md" and named the file explicitly.
- **Wait for approval (§7):** it ended by asking which meaning of "partial payments" was intended, and offered a plan "before touching anything".
- **Conventions (§4):** it planned new resolvers guarded with `requireAdmin`/`requireTenant` and new schema fields "with docstrings".
- **Verification (§6):** it proposed extending the existing `verify:*` scripts instead of inventing test commands.

### 4. Did it avoid modifying files?

**Yes.** `git status` after the run showed no changes to application code. The only new files were the evidence documents and screenshots.

### 5. Were there any incorrect assumptions or areas requiring verification?

**A few points are inferences rather than verified facts:**

- The risk that an admin edit could overwrite a concurrent tenant payment is reasoned from the code, not reproduced.
- `backend/src/config/db.ts` is listed "if entities are listed there". The agent did not confirm this.
- The `STATUS_PREDICATES` line range (`payment.service.ts:542-549`) was not independently checked.

It also reframed the question: partial payments already work, and the real gap is that individual installments are not recorded. That challenges the premise of the prompt instead of building something unnecessary, and it is correct.

## 7. Conclusion

After `/clear`, the agent started a new conversation with no memory of the admin-search investigation. It still investigated a completely different area, rent payments, accurately and in line with the project's rules.

The conversation was reset, but `AGENTS.md` was loaded again automatically through `CLAUDE.md`. This shows the difference between conversational context, which `/clear` removes, and repository context, which persists.

As with the earlier runs, the detailed findings came from fresh inspection of the code. `AGENTS.md` did not supply them. Its effect shows in *how* the agent worked: no file changes, approval asked before migrations or a plan, existing guards and verify scripts reused.

**Result:** The agent re-grounded successfully on an unrelated task after `/clear`, using persistent repository context plus fresh inspection.

**Code safety:** No application code was modified.
