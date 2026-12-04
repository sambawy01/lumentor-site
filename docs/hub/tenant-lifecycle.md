# Hub spec — Tenant lifecycle (locked)

**Status:** locked requirements, 2026-12-04. These six features are in scope for the
Hub and apply to every product (Invitation Link, Partita, and every product added
later). Numbers marked *(proposed)* are defaults to confirm, not locked.

Origin: feature checklist taken from it-projects-llc/odoo-saas-tools (design ideas
only, no code reused: that project is Odoo-specific and unmaintained since 2020).

## The lifecycle

```
signed_up → provisioning → trialing → active ⇄ past_due → canceled
                 │                                           │
                 └── provisioning_failed (alert tech)        ▼
                                              suspended → archived → deleted
```

Every product reports these states to the Hub with the same names. The Hub keeps one
tenant registry across all products: `tenant_id`, `product`, `owner_email`, `plan`,
`state`, `trial_ends_at`, `current_period_end`, `last_active_at`, `created_at`.

## 1. Signup
- Each product emits `tenant.signed_up` to the Hub (`POST /events`) with source/UTM.
- Hub shows signups per product, per day and per channel; the analyst uses UTM for CAC.
- Basic abuse checks per product (disposable emails, repeated signups from one IP);
  flagged signups go to the PA, never auto-blocked.

## 2. Automatic workspace provisioning
- The product creates the tenant's workspace on signup and emits
  `tenant.provisioned` or `tenant.provisioning_failed`.
- Hub action `POST /hub/v1/actions/provision` retries a failed provisioning (tech bot
  may retry automatically up to 3 times *(proposed)*, then escalates).
- Alert if provisioning takes longer than 5 minutes *(proposed)*.

## 3. Trials
- Trial length per product and plan, configured in the Hub *(proposed: 14 days)*.
- Events: `trial.started`, `trial.ending_soon` (T-3 days *(proposed)*),
  `trial.converted`, `trial.expired`.
- Trial reminder emails use templates approved once by the owner; after approval
  they send automatically. Template changes need approval again.
- Hub action `extend_trial` (owner approval, or auto within a limit the owner sets).

## 4. Subscriptions
- States: `trialing`, `active`, `past_due`, `canceled`, `expired`.
- Payment-provider webhooks (Stripe, Paymob, or whichever each product uses) are
  normalised into one Hub subscriptions table; MRR, churn and revenue are computed
  from it in SQL views (the analyst reads only these views).
- Dunning: on `payment.failed`, retry schedule plus reminder emails
  *(proposed: day 0, 3, 7)*; after the last retry the tenant moves to `canceled`.
- Hub actions: `change_plan`, `cancel`, `refund` — always owner approval.

## 5. Automatic backups
- Every product database backed up daily *(proposed)*, kept 30 daily + 12 monthly
  *(proposed)*, stored outside the hosting provider (e.g. S3-compatible bucket).
- Each backup emits `backup.succeeded` / `backup.failed`; the tech bot checks daily and
  alerts on any missing or failed backup.
- Restore test once a month *(proposed)* into a scratch database, reported by tech.
- Per-tenant export (`export_tenant`) available on request and before any deletion.

## 6. Deleting inactive tenants
Policy, in order — no step may be skipped:
1. Tenant is `canceled`/`expired` and inactive for 30 days *(proposed)*.
2. Warning emails at T-14 and T-3 days *(proposed)* before suspension.
3. `suspended`: no access, data intact; reactivation possible.
4. `archived` after 60 days *(proposed)*: full tenant export verified and stored.
5. `deleted` after 90 days *(proposed)* — **only with the owner's explicit approval**,
   and only if the archive export for that tenant is verified.
- Paying tenants are never in this flow. Deletion is never automatic, never by cron
  alone, and never on a bot's own decision.
- Retention periods must be checked against Egypt's Personal Data Protection Law
  (Law 151 of 2020) and the markets each product sells to.

## Hub contract additions
- **Events (product → Hub):** `tenant.signed_up`, `tenant.provisioned`,
  `tenant.provisioning_failed`, `tenant.active` (heartbeat for `last_active_at`),
  `trial.*`, `subscription.*`, `payment.succeeded|failed`, `backup.succeeded|failed`.
- **Actions (Hub → product):** `provision`, `extend_trial`, `change_plan`, `cancel`,
  `refund`, `suspend`, `reactivate`, `export_tenant`, `archive_tenant`,
  `delete_tenant`.

## Who does what
| Area | Bot | Without asking | Asks the owner |
|---|---|---|---|
| Signups, trials, conversion | analyst | report, recommend | — |
| Provisioning failures | tech | retry (limited), alert | anything beyond retry |
| Trial & dunning emails | content (templates) | send approved templates | new/changed templates |
| Subscriptions & refunds | PA | report | change plan, cancel, refund |
| Backups | tech | verify, alert, restore test to scratch | restore to production |
| Inactive tenants | PA | warn, suspend per policy | archive, delete |
