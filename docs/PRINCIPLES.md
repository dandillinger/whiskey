# Principles (moved from USER_STORIES.md)

Moved verbatim from `USER_STORIES.md` (Marathon 0: Foundation) on 2026-11-28 by projects:US-364, because `~/Projects/projects/standards/STORIES.md` keeps copied rule blocks out of story files. Most of the principles come from a template written for Railway apps and don't apply to this static Pages site; the rules for this repo are in `CLAUDE.md` and `DUET.md`. The Story Status table that followed was removed: each story's heading holds its status.

### Project Context

Jekyll site for the Washington Wild auction lot, one year at a time, served by GitHub Pages at `https://whiskey.dandillinger.com/` from `main` (custom domain in `CNAME`, HTTPS enforced). **This repo is public**: everything committed here, this file included, is world-readable, so no story writes a secret, a private path's contents or an audit finding into it. Site work is tracked in maindesk Epic 31; copy and research live in `wawild/writing/`.

The principles and governance rules below are copied unchanged from the canonical template. Several are written for deployed Railway apps and don't apply to a static Pages site; they stay so the rules match the template. The template's "Instructions for AI: Railway CLI Access" section is left out: this repo has no Railway project.

### AI-led Development Principles

1. **Data persistence** — All data, settings, and auth must persist across sessions and redeploys. Use Railway volumes for SQLite; databases for operating data; env vars for secrets. No ephemeral storage for production state.
2. **Operating data in DB** — Keep operating data in databases, not in repo or code. Migrate file-based storage (grade JSON, audit logs, parsing logs) to DB. Repo holds config and code only.
3. **No app writes to repo** — Apps and scripts must not write to repo paths (e.g. `docs/operational/`). Generated artifacts (retrieval logs, rule-candidates, whitelist-candidates) go to volume-backed storage or DB, not into the repo.
4. **Railway CLI first** — Prefer Railway CLI (`railway run`, `railway link`, `railway logs`, `railway variables`) over dashboard for operations when possible. Scripts and runbooks should use CLI commands.
5. **Runbooks for operations** — Document operational procedures (e.g. token refresh, backup/restore) in runbooks under `docs/operational/`. Link from user stories when relevant.
6. **Audit before reimport** — Before reimport or bulk reprocess, audit the log/source against the persistent database to detect drift and inconsistencies.
7. **Development workflow** — Design in Chat → User Stories → Plan Marathon → Marathon Preflight Checks (AI validates Railway readiness via CLI: `railway status`, `railway variables`, `railway volume list`) → Code in Terminal → Update User Stories with Progress → Repeat.
8. **Practical tests per feature** — For every feature, add practical tests to `docs/application/PRACTICAL_TESTING_GUIDE.md`.
9. **Stories and marathons only** — No phases; organize work as stories within marathons.
10. **Deploy and configure in same story** — Any story that adds automation, schedulers, or env-configurable features is not complete until: (1) code merged and deployed, (2) required env vars set in Railway production, (3) feature verified live (e.g. curl status endpoint). Do not split "build" and "configure in production" into separate stories. No deferred enablement.
11. **Acceptance Criteria Must Be Verifiable in Production** — "Done" requires production verification, not just code merged. Include specific verification steps: curl commands, Railway CLI checks, database queries. No "implementation complete" without "behavior validated in production".
12. **No Stub Methods** — Stories cannot be marked complete with stub/placeholder implementations. If persistence is in scope, actual DB writes required. Red flags: `// TODO`, `return null`, `throw new Error('Not implemented')`.
13. **Data Migration Trilogy Pattern** — Migration story: Move historical data (script + verification). Runtime story: Change application code. Validation story: Verify both old and new data work. Example: US-211 should have included production execution, not just script creation.
14. **Validate Incrementally, Not at Marathon End** — Validation after each major change, not deferred to completion story. Acceptance criteria include "verify in production" step. Anti-pattern: "We'll test everything in the completion story".
15. **AI Behavior Must Be Tested** — Test with real production data. Verify schema conformance (not just prompt instructions). Add post-processing validation/enforcement. Include negative cases.
16. **Dev/Prod Parity Verification** — Scripts must run in both dev and production. "Done" requires production database verification. Use Railway CLI: `railway run sqlite3 data/foo.db "SELECT COUNT(*)..."`.
17. **Rule Effectiveness Testing** — Verify rule matches expected inputs (not just "no errors"). Test against production email corpus. Include match count in acceptance criteria.

**Motivation:** Analysis of M0-M21 revealed 35+ fix stories. Key examples: US-206 (done without validation), US-211 (script created but not run), US-107 (dev-only execution), US-214 (validation revealed 4 incomplete stories). See US-223-227 for specific cases.

### Story Governance (Canonical Rules)

1. Priority order is authoritative and must be maintained in strict sequence.
2. `Priority` is positional (1..N) and must be renumbered after any reorder.
3. Each story has an immutable `Story ID` (`US-###`) that never changes.
4. Dependencies and cross-references must use immutable `Story ID`, not priority number.
5. If priorities change, update the priority list first, then update affected story details.
6. Automation/config stories include production enablement — If a story introduces env vars that enable a feature (e.g. ONGOING_IMPORT_ENABLED, PLAN_SCHEDULER_ENABLED), acceptance criteria must include: set vars in Railway via CLI, redeploy, verify via status endpoint. Story is incomplete until production is configured.

**Automation story checklist (must be in acceptance criteria):**
- Code merged; Railway auto-deploys from main
- Env vars set: `railway variables --set "KEY=value"` from correct service directory
- Redeploy if vars changed after last deploy: `railway redeploy -y`
- Verify: curl the feature's status endpoint (e.g. /api/email-processor/ongoing-import/status)
- Script execution: If story creates backfill/migration/audit script, AC must include production execution + verification

### Story Status

**Progress (Oct 21, 2026):** M1–M3 run and complete; all three gates passed (US-005, US-010, US-012). Every story is autonomous and each marathon ends in an autonomous verification gate (Dan, 10/21/2026: no 🔑 stories and no manual gates for the migration). When a gate passes, the next marathon starts. Permission prompts during a run (`git push`, `rm -rf`, Touch ID) are Dan's approvals on steps the session takes, not manual stories.

**Finished marathons** (2026-11-29, projects:US-381): closed marathons move from `USER_STORIES.md` to `USER_STORIES_DONE.md` 30 days after closing, so a search for a story ID reads both files.
