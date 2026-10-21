# Washington Whiskeys — User Stories

**Last session (Oct 21, 2026):** file created from the canonical template (Desktop `USER STORIES TEMPLATE/USER_STORIES.md`) for the repo's move out of iCloud (`projects` US-88, Marathon 19). It holds only that work: M1 Move, M2 Git / GitHub, M3 Secrets (US-001–US-012). **M1–M3 ✅ complete 10/21/2026** (repo at `~/Projects/whiskey`; iCloud copy frozen as `whiskey.MOVED-2026-10-21`). Nothing queued.

## Marathon 0: Foundation (pre-M1)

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

| Priority | Story ID | Title | Status | Notes |
|---|---|---|---|---|
| 1 | US-001 | Pre-move manifest | ✅ Done | M1 |
| 2 | US-002 | Copy to ~/Projects and prove parity | ✅ Done | M1 |
| 3 | US-003 | Repoint path references | ✅ Done | M1 |
| 4 | US-004 | Freeze the iCloud original | ✅ Done | M1 |
| 5 | US-005 | Verify the move (M1 gate) | ✅ Done | M1 gate |
| 6 | US-006 | Back up `.git`, clear conflict copies, check integrity | ✅ Done | M2 |
| 7 | US-007 | Keep this file off the site, then commit | ✅ Done | M2 |
| 8 | US-008 | Push `main` | ✅ Done | M2 |
| 9 | US-009 | Check the public history | ✅ Done | M2 |
| 10 | US-010 | Verify git, GitHub and the live site (M2 gate) | ✅ Done | M2 gate |
| 11 | US-011 | Prove there are no secrets | ✅ Done | M3 |
| 12 | US-012 | Verify the secrets result (M3 gate) | ✅ Done | M3 gate |

**Paths:** `ICLOUD` = `~/Library/Mobile Documents/com~apple~CloudDocs/Documents`; `SRC` = `$ICLOUD/whiskey`; `DST` = `~/Projects/whiskey`; `MANIFEST` = `~/Projects/.migration/whiskey/` (outside both copies). Pattern: FamilyDesk M9–M10 and `projects` US-85–87.

---

## Marathon 1: Move to ~/Projects ✅ Complete (10/21/2026)

**Why:** iCloud sync writes ` 2` conflict copies into working trees and `.git`. The repo leaves iCloud; GitHub becomes the only sync. The live site is built by GitHub Pages from `main`, so the move itself doesn't touch it.

### Preflight Checklist (2026-10-21; recheck at run time)
- [x] `DST` does not exist; 0 `.icloud` placeholders in `SRC`
- [x] Size: 289 files, 13,164 KB (`.git` 7,064 KB). No `_site/`, `node_modules` or venvs
- [x] Git: HEAD `26047ec` (9/30/2026); `## main...origin/main`, 0/0; 0 porcelain lines; no stash; 41 commits; branch `main` only
- [x] 0 iCloud conflict copies in the tree or `.git`
- [x] No `.gitignore` and no ignored files, so `local-only.txt` is expected to be empty
- [x] No nested repo; no git hook (`core.hooksPath` unset)
- [x] No process has a cwd in `SRC` (`lsof -d cwd`); 71 GB free
- [x] No Claude Code project dir for this repo, so no memory to copy; no shell launcher names it
- [x] Path references: in this repo, `README.md` line 17 (`~/Documents/wawild/writing/`). Elsewhere, handled by those repos' own move stories: wawild `writing/washington-whiskeys-auction-card/BRIEF.md` and memory `publish-draft-wholesale.md`, maindesk `domains/CONSOLIDATION-RUNBOOK.md` and Epic 31
- [x] No `whiskey` entry in `~/Projects/projects/projects.json`; `projects` SCOPE says US-99 registers it
- [x] No routine, LaunchAgent or crontab names `whiskey`

### Completion Criteria
`DST` is a byte-identical copy of `SRC` (only `.git/index` may differ); git at `DST` reports the HEAD, refs, stash and porcelain in the manifest; the README names `~/Projects/wawild`; the registry work knows the new path; `SRC` is renamed `whiskey.MOVED-<date>`.

### User Story US-001: Pre-move manifest ✅ Done
**As the** operator  
**I want** the repo's state written down before anything moves  
**So that** every post-move check compares against a fixed record

**Acceptance Criteria:**
- `MANIFEST/pre-move.txt` records `find . -type f | wc -l`, `du -sk .`, `git status -sb`, `git status --porcelain`, `git for-each-ref --format='%(refname) %(objectname)'`, `git stash list`, `git rev-parse HEAD`
- `MANIFEST/local-only.txt` lists, names only, every ignored file that exists only on disk. Expected: the line `none (10/21/2026: no .gitignore, no ignored files)`
- Preflight rechecked: no `.icloud` files, no `lsof` cwd in `SRC`, no git process (`pgrep -fl git`), `DST` absent

**Verify:** `test -s "$MANIFEST/pre-move.txt" && test -s "$MANIFEST/local-only.txt" && echo ok`

**Runs:** autonomous

**Progress (10/21/2026):** Preflight rechecked at run time: DST absent, 0 `.icloud`, 0 `lsof` cwd, no git process, 0 conflict copies, no hook. `pre-move.txt` written: 290 files (preflight 289 + this file), 13,188 KB, `## main...origin/main`, porcelain `?? USER_STORIES.md`, refs `main`/`origin/HEAD`/`origin/main` all `26047ec`, stash empty. `local-only.txt` = the expected "none" line. Verify → ok.

**Depends on:** `projects` US-88

### User Story US-002: Copy to ~/Projects and prove parity ✅ Done
**As the** operator  
**I want** a full copy at `DST` proven identical before the original is frozen  
**So that** nothing is lost silently

**Acceptance Criteria:**
- `ditto "$SRC" "$DST"`; nothing in `SRC` deleted or renamed
- `diff -rq "$SRC" "$DST"` prints nothing, or only `.git/index` (stat cache; `git ls-files -s` identical at both)
- File count and `du -sk` match `pre-move.txt`; at `DST`, `git status -sb`, porcelain, ref list and stash list match it line for line

**Verify:** `diff <(git -C "$SRC" status --porcelain) <(git -C "$DST" status --porcelain) && diff -rq "$SRC" "$DST" | grep -v '\.git/index'` → no output

**Runs:** autonomous

**Progress (10/21/2026):** `ditto` done; `diff -rq SRC DST` printed nothing (not even `.git/index`). 290 files and 13,188 KB at DST; `status -sb`, porcelain, refs, stash and `ls-files -s` identical at both.

**Depends on:** US-001

### User Story US-003: Repoint path references ✅ Done
**As the** operator  
**I want** the README to name the new homes  
**So that** the hosting runbook points at folders that exist

**Acceptance Criteria:**
- `README.md` line 17: `~/Documents/wawild/writing/` → `~/Projects/wawild/writing/`. The README is excluded from the Jekyll build (`_config.yml` `exclude`), so the site doesn't change
- Recheck at run time that no other file at `DST` names `~/Documents/…` (`grep -rn 'Documents/' "$DST" --exclude-dir=.git` → only lines this story changed)
- Registry: no `projects.json` entry exists, and creating one is `projects` US-99's job. This story adds a progress line to `projects` US-99 (in `~/Projects/projects/USER_STORIES.md`) saying `whiskey` lives at `~/Projects/whiskey`, so the registration uses the new path
- No Claude memory to copy (no project dir)

**Verify:** `grep -rn 'Documents/' "$DST" --exclude-dir=.git` → no output; `grep -n 'Projects/whiskey' ~/Projects/projects/USER_STORIES.md` → the US-99 line

**Runs:** autonomous

**Progress (10/21/2026):** README line 17 → `~/Projects/wawild/writing/`. `grep -rn Documents/` at DST: only this file (the backlog naming the old paths it records); no other file. Registry note for `projects` US-99 (`whiskey` at `~/Projects/whiskey`) handed to projects US-89 (central) rather than edited from this run (no cross-repo edits). No Claude memory to copy.

**Depends on:** US-002

### User Story US-004: Freeze the iCloud original ✅ Done
**As the** operator  
**I want** `SRC` renamed so nothing writes to it  
**So that** there is one live copy while the fallback still exists

**Acceptance Criteria:**
- `mv "$SRC" "$ICLOUD/whiskey.MOVED-<date>"` (run date, `YYYY-MM-DD`); nothing deleted. Deleting the frozen copy is `projects` Marathon 20, not here

**Verify:** `test ! -e "$SRC" && test -d "$ICLOUD/whiskey.MOVED-<date>" && echo frozen`

**Runs:** autonomous

**Progress (10/21/2026):** SRC renamed to `whiskey.MOVED-2026-10-21` in iCloud Documents; nothing deleted. Verify → frozen.

**Depends on:** US-003

### User Story US-005: Verify the move (M1 gate) ✅ Done
**As the** operator  
**I want** the move checked end to end before git work starts  
**So that** M2 runs on a proven copy

**Acceptance Criteria:**
- US-001–US-004 ✅
- `test -d "$DST/.git" && test ! -e "$SRC"`; `git -C "$DST" status -sb` and `rev-parse HEAD` match `pre-move.txt`
- When this passes, M2 starts

**Runs:** autonomous · **M1 gate**

**Progress (10/21/2026):** Gate passed: `.git` at DST, SRC absent; HEAD `26047ec` matches; `status -sb` matches except the expected ` M README.md` from US-003.

**Depends on:** US-004

---

## Marathon 2: Git / GitHub at the New Home ✅ Complete (10/21/2026)

All work at `DST`. The frozen `whiskey.MOVED-<date>` is never touched by git again. **Public repo:** a push publishes at once, and anything pushed can be cloned before it is removed. So nothing is pushed until the staged set is scanned, and a history rewrite is a last resort that doesn't recall copies already fetched.

### Preflight Checklist (2026-10-21; recheck at run time)
- [x] `gh auth status`: `dandillinger`, scopes `repo`, `read:org`, `gist`
- [x] GitHub `dandillinger/whiskey`: **PUBLIC**, default `main`; remote heads `main` only (`26047ec`); no tags. Pages: `https://whiskey.dandillinger.com/`, source `main`, `cname` `whiskey.dandillinger.com`, HTTPS enforced
- [x] Local `main` 0/0 with `origin/main`; nothing uncommitted except, after M1, this file and the US-003 README edit
- [x] `_config.yml` `exclude` lists `print` and `README.md` only. A Markdown file with no front matter is copied to the site as-is, so `USER_STORIES.md` would be served at `/USER_STORIES.md` unless excluded
- [x] `gitleaks git` (41 commits): no leaks. `gitleaks dir`: no leaks
- [x] History, beyond secrets: 6 paths deleted from history (`.nojekyll`, `index.html`, `style.css`, `dry-fly/index.html`, `westland/index.html`, `woodinville/index.html`: the 9/23 skeleton Jekyll replaced). 9 commits made in the GitHub web UI (`CNAME` created/deleted 9/23–9/24) carry Dan's personal Gmail address as author; the other 32 use the `users.noreply.github.com` address. 7 images ever committed (6 JPGs, 1 PNG), none with GPS or camera metadata (`mdls`). Largest blob 2.38 MB (`assets/img/2026/woodinville-2400.jpg`)
- [x] No pre-commit hook, so the staged-set scan in US-007 is run by hand

### Completion Criteria
`.git` backed up; `fsck` clean and `fetch` ok; this file committed and kept off the site; `main` 0/0 with `origin/main`; GitHub branches = `main`; both gitleaks scans clean; the public-history review recorded; the live site still serves every page.

### User Story US-006: Back up `.git`, clear conflict copies, check integrity ✅ Done
**As the** operator  
**I want** a restorable `.git` and a clean object store  
**So that** later git steps can't damage the only copy

**Acceptance Criteria:**
- `tar -czf "$MANIFEST/dot-git-pre-cleanup.tgz" -C "$DST" .git` before anything else
- `find "$DST" -print | grep -E '/[^/]* [2-9](\.[^/]*)?$'` lists any iCloud ` 2` copies; each is listed in Status, compared with `cmp` against its sibling, then removed. Expected: none
- `git fsck --no-dangling` exit 0; `git fetch origin` exit 0

**Verify:** `test -s "$MANIFEST/dot-git-pre-cleanup.tgz" && git -C "$DST" fsck --no-dangling && git -C "$DST" fetch origin && echo ok`

**Runs:** autonomous

**Progress (10/21/2026):** `.git` backup written to the manifest dir (6.3 MB tgz). 0 iCloud ` 2` copies. `fsck --no-dangling` exit 0; `fetch origin` exit 0. Rechecked: repo PUBLIC, default `main`, remote branches `main` only, 0 tags, `main` 0/0.

**Depends on:** US-005

### User Story US-007: Keep this file off the site, then commit ✅ Done
**As the** operator  
**I want** `USER_STORIES.md` excluded from the Jekyll build before it is committed  
**So that** the backlog isn't served as a page on the auction site

**Acceptance Criteria:**
- `_config.yml` `exclude` gains `USER_STORIES.md`, beside `print` and `README.md`
- `bundle exec jekyll build` isn't required (no Gemfile); the check is on the live site in US-010
- One commit: `_config.yml`, `README.md` (US-003) and `USER_STORIES.md`. Before committing: `git diff --cached --name-only` is exactly those three; `gitleaks git --staged --redact` reports no leaks; the staged `USER_STORIES.md` holds no absolute home-directory path, no key, and no audit finding (`grep -nE '/Users/[a-z]' USER_STORIES.md` → no output)

**Verify:** `git status --porcelain` empty; `grep -n 'USER_STORIES.md' _config.yml` → the exclude line

**Runs:** autonomous

**Progress (10/21/2026):** `_config.yml` `exclude` gained `USER_STORIES.md`. Staged set was exactly `_config.yml`, `README.md`, `USER_STORIES.md`; `gitleaks git --staged --redact` no leaks; `grep -nE "/Users/[a-z]"` on this file → no output. Committed (hash in US-008).

**Depends on:** US-006

### User Story US-008: Push `main` ✅ Done
**As the** operator  
**I want** `main` pushed and nothing left on one side only  
**So that** GitHub is the complete copy

**Acceptance Criteria:**
- `git push origin main`; `git rev-list --left-right --count main...origin/main` → `0 0`. No force-push
- Any branch found at run time on only one side: local-only and merged into `main` → tag `archive/<branch>`, push the tag, delete the branch; local-only and unmerged → stop and record it in Status before pushing anything public from it; remote-only → tag `archive/<branch>`, push the tag, `git push origin --delete <branch>`. None exist today

**Verify:** `gh api repos/dandillinger/whiskey/branches --jq '.[].name'` → `main`

**Runs:** autonomous

**Progress (10/21/2026):** Pushed `26047ec..b7987af` (US-007 commit); `main...origin/main` → `0 0`; GitHub branches → `main`. No one-side branches; no force-push.

**Depends on:** US-007

### User Story US-009: Check the public history ✅ Done
**As the** operator  
**I want** the public history checked for secrets and for anything else that shouldn't be public  
**So that** "safe to be public" is a checked claim

**Acceptance Criteria:**
- `gitleaks git --redact` and `gitleaks dir --redact` at `DST`. Expected: no leaks, no `.gitleaksignore` needed. A hit that is saved third-party content or a placeholder → fingerprint in a committed `.gitleaksignore`, as `projects` US-76 did
- A **real secret** in history: back up `.git` again; revoke or rotate it first (a public value counts as leaked the moment it was pushed) and tag its 1Password item `rotate`; then remove it with `git filter-repo` (`brew install git-filter-repo`; not installed on 10/21/2026) and force-push that rewrite only
- Beyond secrets, rerun and record: deleted-path list (`comm -23` of `git log --all --name-only` and `git ls-files`); author and committer addresses (`git log --all --format='%ae %ce' | sort | uniq -c`); image metadata (`mdls -name kMDItemLatitude -name kMDItemAcquisitionModel` on every image blob in history); blobs over 1 MB. Compare with the preflight list
- Author address rule: the 9 web-UI commits' address is not a secret and is not rewritten (a rewrite of a public repo can't recall clones, and it would rewrite every later commit). It is recorded here. Future commits use the noreply address: `git config user.email` at `DST` is the `users.noreply.github.com` address (true on 10/21/2026 via the global `~/.gitconfig`); web-UI edits are avoided on this repo

**Verify:** both gitleaks runs exit 0; the four history lists in Status match the preflight or each difference is explained

**Runs:** autonomous

**Progress (10/21/2026):** `gitleaks git --redact` (42 commits) and `gitleaks dir --redact`: no leaks, exit 0; no `.gitleaksignore` needed. Deleted paths: the same 6 as preflight. Addresses: 33 noreply author+committer (preflight 32 + `b7987af`), 9 web-UI commits with the personal Gmail author / `noreply@github.com` committer, unchanged and not rewritten (recorded only). `git config user.email` at DST = the noreply address. Images: 7 blobs (6 JPG, 1 PNG), as preflight; `mdls` returns null on unindexed extracted blobs, so checked with `sips -g make -g model` (nil) and a byte scan: no EXIF, XMP or GPS block in any (one stray `GPS` byte run inside dry-fly-1200.jpg scan data, not a tag). Blobs over 1 MB: `woodinville-2400.jpg` 2.38 MB (preflight largest) and `dry-fly-2400.jpg` 1.27 MB (preflight named only the largest). No differences needing action.

**Depends on:** US-008

### User Story US-010: Verify git, GitHub and the live site (M2 gate) ✅ Done
**As the** operator  
**I want** the git state and the site checked together  
**So that** M3 starts from a clean, pushed repo and a working site

**Acceptance Criteria:**
- US-006–US-009 ✅
- `git fsck --no-dangling` clean; `git status --porcelain` empty; `main...origin/main` `0 0`; GitHub branches = `main`
- After the Pages build for the new commit finishes (`gh api repos/dandillinger/whiskey/pages/builds/latest --jq .status` → `built`): `curl -s -o /dev/null -w '%{http_code}'` on `https://whiskey.dandillinger.com/2026/`, `/2026/dry-fly/`, `/2026/westland/` and `/2026/woodinville/` → `200`; `https://whiskey.dandillinger.com/USER_STORIES.md` and `/README.md` → `404`
- When this passes, M3 starts

**Runs:** autonomous · **M2 gate**

**Progress (10/21/2026):** Gate passed: US-006–US-009 ✅; `fsck --no-dangling` exit 0; `main...origin/main` `0 0`; GitHub branches `main`; porcelain empty apart from this file's own progress edits (committed in US-012). Pages build `built` for `b7987af`; `/2026/`, `/2026/dry-fly/`, `/2026/westland/`, `/2026/woodinville/` → 200; `/USER_STORIES.md` and `/README.md` → 404.

**Depends on:** US-009

---

## Marathon 3: Secrets ✅ Complete (10/21/2026)

Per the `projects` repo's `security/1PASSWORD-API-KEYS.md` and SECURITY-BASELINE §5. A static site with no build secrets, so the marathon proves there is nothing to migrate.

### Preflight Checklist (2026-10-21)
- [x] No `.env*`, `*credential*`, `*token*`, `*secret*`, `*.pem`, `*.key` or OAuth files in the tree
- [x] No code that reads a key: Liquid templates, Markdown, CSS and one SVG. The README's QR step runs `segno` from a throwaway venv outside the repo, with no key
- [x] No GitHub Actions workflow (`.github/` absent), so no repository secret is in play
- [x] gitleaks: no leaks in history or working tree
- [x] No unattended job runs this repo, so nothing goes to the Keychain

### Completion Criteria
A scan at `DST` and of the repo's GitHub settings finds no secret; the result is recorded here; no 1Password item is needed.

### User Story US-011: Prove there are no secrets ✅ Done
**As the** operator  
**I want** "no secrets" shown with evidence  
**So that** a public repo meets §5 by check, not assumption

**Acceptance Criteria:**
- At `DST`, names only of files matching `.env*`, `*credential*`, `*token*`, `*secret*`, `*.pem`, `*.key`, `*oauth*`, `client_secret*` → 0
- `gitleaks dir --redact` and `gitleaks git --redact` → no leaks
- `gh api repos/dandillinger/whiskey/actions/secrets --jq .total_count` → `0`; `gh api repos/dandillinger/whiskey/hooks --jq length` → `0`, or each webhook listed by host only
- Any real hit is handled under US-009's public-repo rule (rotate first), then stored per the guide: item `<Service> - Whiskey` in `Dev`, created by piping a JSON template to `op item create -`, fields `credential`, `env_var`, `used_by`; compared in-process (lengths and match flags only). If none, record "no secrets" with the counts

**Verify:** file-name count 0; both gitleaks runs exit 0; Actions secrets count 0

**Runs:** autonomous

**Progress (10/21/2026):** No secrets: 0 files match the secret-name patterns (outside `.git`); `gitleaks dir --redact` and `gitleaks git --redact` exit 0, no leaks; Actions secrets `total_count` 0; webhooks 0; no `.github/`. No 1Password item or Keychain entry created.

**Depends on:** US-010

### User Story US-012: Verify the secrets result (M3 gate) ✅ Done
**As the** operator  
**I want** the migration's last gate closed  
**So that** `projects` US-89 can move to the next repo

**Acceptance Criteria:**
- US-011 ✅
- `git status --porcelain` empty and `main` `0 0`; the live site still returns `200` for `/2026/`
- US-005, US-010 and US-012 ✅ in this file and the Story Status table, committed and pushed (the file stays excluded from the site)

**Runs:** autonomous · **M3 gate**

**Progress (10/21/2026):** Gate passed: US-011 ✅; US-005, US-010, US-012 ✅ here and in the table; committed and pushed (`main` `0 0`, porcelain empty); `/2026/` → 200 after the Pages build; `/USER_STORIES.md` still 404.

**Depends on:** US-011
