# Progress Log — aa-ecosystem

---

## [2026-08-10] Design pass #3 — Training Lifecycle Reminder emails, centered logo + bold key info

Two small corrections from Gino on design pass #2: (1) the logo should be
centered, not left-aligned — `_header()` in `email_templates.py` updated
(`align="center"` on the cell, `margin:0 auto` on the `<img>`); (2) bold key
information (training names, dates, deadlines, pending-applicant counts)
throughout the body copy for scannability — added `<strong>` around training
titles/plan names, `Start_Date`/`End_Date` values, P1/P2's evaluation
deadline, and C4's pending-applicant count, across all 8 templates (several
already bolded the training title; the gap was mainly dates and deadlines).

Full test suite still green (48 passed). Re-sent all 8 sample test emails
with both fixes for Gino's review.

---

## [2026-08-10] Design pass #2 — Training Lifecycle Reminder emails, table-based/inline-style markup

Gino reported the first design pass (below) "looks bad" in his real inbox —
plain edge-to-edge layout, oversized logo, default blue hyperlinks instead of
styled buttons — and asked whether HTML email is done differently (citing
Zoho CRM's outbound mail as looking better). Root cause: the previous markup
used a `<style>` block with CSS classes (`.header`, `.btn`, `.brand-footer`),
which many email clients (Outlook desktop notably, some Gmail rendering
paths) strip or ignore, silently falling back to unstyled HTML. The emails
were already HTML — the markup technique was the problem.

Rebuilt `functions/reminder-job/email_templates.py`'s shared layout entirely
on **table-based markup with inline `style="..."` attributes**, no `<style>`
block or CSS classes anywhere — the same technique already proven working in
`functions/monitor-job/email_report.py`, and the standard approach real ESPs
(including Zoho's own outbound mail) use for exactly this reason.

New frame (matches the reference KONEKSI/AktivAsia email Gino provided):
thin maroon bar → white content card (small 150px-wide left-aligned logo +
body text) → maroon divider → cream "AktivAsia LTD." footer band (ABN,
contact links, address) → maroon bar. Buttons are now a single-cell
`<table>` rather than a styled `<a>` (Outlook's Word rendering engine
mis-renders `<a>` padding/border-radius but respects it inside a table
cell) — a `_btn(href, label)` helper replaces every prior `<a class="btn">`
usage across all 8 templates; a few (in `c5_email`) needed restructuring
since a `<table>` can't validly nest inside a `<p>`.

Full test suite still green (48 passed). Re-sent all 8 sample test emails
with the new design for Gino's review.

---

## [2026-08-10] Design pass — Training Lifecycle Reminder emails, after Gino's visual review

Gino reviewed the 8 sample test-sends (see "Test-send findings" below) against
a reference AktivAsia email (KONEKSI mentorship report) and asked for two
changes:
1. **C1's participant-plan table** ("Training Name | Planned Month | Status"
   3-column table) looked cramped — replaced with a flat bullet list,
   `Training Name - Status (Planned Month)`.
2. **Header/footer branding** — added the standalone AktivAsia logo (not the
   KONEKSI-combo one used elsewhere in the portal) as an inline embedded
   header image, and a cream/maroon "AktivAsia LTD." footer band (ABN,
   contact links, address) matching the reference email's style, replacing
   the old plain "contact X" footer line (kept, now sitting above the brand
   band).

**Files changed:**
- `functions/reminder-job/email_templates.py` — C1's table → `<ul>` list;
  new `_brand_footer()`; header now `<img src="cid:...">` referencing an
  inline-attached logo instead of styled text
- `functions/reminder-job/AktivAsia.png` (new) — the logo file itself,
  copied from `portal/img/AktivAsia.png` (which Gino saved from a chat
  attachment). **Deliberately a separate copy, not a shared path** — Catalyst
  deploys `functions/reminder-job/` and the `portal/` static site as
  independent artifacts (`catalyst.json`'s `slate` vs. `functions` sections),
  so a relative path reaching into `portal/img/` would resolve locally but be
  missing entirely from the deployed function's zip. If the logo changes,
  both copies need updating.
- `functions/reminder-job/email_config.json` (new) — same fix applied to a
  latent bug found while doing the logo fix: `reminder.py` was reading
  `../../data/email_config.json`, outside the function's own directory,
  which would have failed the same way once actually deployed (never caught
  locally, since the local dry-run always has the full repo checkout on
  disk). Now a local copy; keep in sync with `data/email_config.json` if
  country team addresses change.
- `functions/reminder-job/gmail_sender.py` — `build_message()`/`send_email()`
  now accept `inline_images: {content_id: bytes}`, switched the MIME
  container from `multipart/alternative` to `multipart/related` (correct
  structure for an HTML document referencing its own embedded parts).
  Chose `cid:` inline attachment over a `data:` URI because some clients
  (Outlook desktop notably) strip `data:` URIs from HTML email.
- `functions/reminder-job/reminder.py` — loads the logo once at import
  (`_LOGO_BYTES`) and passes it to every `_send()` call.

Full test suite still green after these changes (48 passed). Re-sent all 8
sample test emails with the new design for Gino's review.

---

## [2026-08-10] Built — Training Lifecycle Reminders (functions/reminder-job/) — CODE COMPLETE, NOT YET DEPLOYED

Built the full 8-email reminder automation spec'd in
`docs/AktivAsia Automation Email (2).docx` (C1–C6 country-team milestone
reminders, P1/P2 participant 6-month Impact Evaluation reminders), as a
third Catalyst cron function, `functions/reminder-job/`. See CLAUDE.md's
new "Third Catalyst Function" section for the full design (trigger table,
6-month-completed signal, sender identity, state shape, links config).

**Replaces and deletes** the old fixed-day-offset system: `tools/reminder_engine.py`,
`tools/reminder_logic.py`, `tools/email_templates.py`, `register_reminder_task.bat`,
and their test files (`tests/test_reminder_logic.py`, `tests/test_email_templates.py`).
`data/email_config.json` (country → email mapping) is reused as-is — no changes needed.

**Files added:**
- `functions/reminder-job/` — `crm_auth.py`, `crm_fetch.py`, `gmail_sender.py`,
  `state_store.py`, `links.py`, `email_templates.py`, `reminder.py` (orchestrator,
  supports `--dry-run` locally), `main.py`, `checks/` (8 modules, one per email,
  plus shared `_dates.py` helpers), `requirements.txt`, `catalyst-config.json`
  (placeholder secrets — Gino must fill in), `catalyst-inputs.json`
- `tools/backfill_graduate_date.py` — the one CRM-write script in this repo
  (dry-run by default, `--apply` required), backfills blank `Deals.Graduate_Date`
  from the linked Training's `End_Date` for graduated Deals. Needed because P1/P2
  anchor to `Graduate_Date`, which is blank on ~80% of graduated Deals.
- `tests/test_reminder_job_checks.py` — 41 new unit tests covering all 8 checks'
  date/window logic (fires-at-boundary, suppressed-outside-window, dedup/pruning,
  6-month-completed stop condition). Full suite: 43 passed (`python -m pytest tests/ -q`).

**Still open before this can run unattended:**
- [ ] Manual Catalyst console setup: create `reminder_state` Data Store table
      (`state_json` text column, same shape as `monitor_state`)
- [x] Fill in real Zoho CRM + Gmail OAuth secrets in
      `functions/reminder-job/catalyst-config.json` — done by Gino, 2026-08-10
- [x] Confirmed via live test send (2026-08-10): `regional@aktivasia.org` is
      NOT a verified Send As alias — see "Sender identity finding" below.
      Fixed by using a separate refresh token per sender.
- [x] `GMAIL_REFRESH_TOKEN_REGIONAL` filled in and live-verified (2026-08-10)
      — see "Sender identity finding, resolved" below. Both tokens confirmed
      correct: `GMAIL_REFRESH_TOKEN` -> `gino@aktivasia.org`,
      `GMAIL_REFRESH_TOKEN_REGIONAL` -> `regional@aktivasia.org`.
- [ ] Run `python tools/backfill_graduate_date.py` (dry-run), review the diff with
      Gino, then `--apply` once approved — P1/P2 will find nothing to send for the
      ~80% of graduated Deals with blank `Graduate_Date` until this runs
- [ ] `python functions/reminder-job/reminder.py --dry-run` against live CRM data
      to sanity-check the milestone math (which Trainings/Deals fire today) before
      first deploy
- [ ] Deploy (`catalyst deploy --only functions:reminder-job`), verify
      `requirements.txt`'s `zcatalyst-sdk==1.3.0` pin survives (see 2026-08-10
      monitor-job deploy gotcha below for what happens if it doesn't)
- [ ] Set daily cron schedule in Catalyst console (mirrors `monitor_job_daily`)
- [ ] Two forms referenced by C5/C6/P1/P2 don't exist yet and are placeholder
      (`TBD_*`) links in `functions/reminder-job/links.py`: a generalized (non-PH-only)
      post-training survey, and the 6-month Impact Evaluation form. Gino to build
      these separately, likely as native Zoho Forms — out of scope for this work.

**Sender identity finding (2026-08-10, live test send):** Gino filled in
`functions/reminder-job/catalyst-config.json`'s Gmail vars by reusing
`monitor-job`'s existing `gino@aktivasia.org` refresh token for
`GMAIL_SENDER_PARTICIPANT=regional@aktivasia.org`, and asked whether that
would work. Verified with a real test send (via that exact token, `From:
regional@aktivasia.org`, to `gino@aktivasia.org`) — the Gmail API call
succeeded with no error, but the message that actually arrived showed
`From: gino@aktivasia.org`, confirming Gmail silently rewrote the sender
because `regional@aktivasia.org` is not a verified "Send As" alias on that
account. A single shared refresh token cannot produce two different `From:`
identities. Fixed by:
- Adding `tools/gmail_auth_regional.py` (variant of `tools/gmail_auth.py`,
  writes to a distinct `.env` key, `GMAIL_REFRESH_TOKEN_REGIONAL`, so it
  doesn't clobber the existing `GMAIL_REFRESH_TOKEN`) — Gino needs to run
  this locally, signed into `regional@aktivasia.org`, to generate its token.
- `functions/reminder-job/gmail_sender.py` now selects the refresh-token env
  var per requested sender (`GMAIL_REFRESH_TOKEN` for `gino@aktivasia.org`,
  `GMAIL_REFRESH_TOKEN_REGIONAL` for `regional@aktivasia.org`) instead of
  always using one token with a different `From:` header.
- `catalyst-config.json`'s `GMAIL_SENDER` reverted to `gino@aktivasia.org`
  (drives C1–C6; Gino had set it to `regional@aktivasia.org`, which would
  have misrouted the country-team emails too) — `GMAIL_SENDER_PARTICIPANT`
  stays `regional@aktivasia.org` (drives P1), and a new
  `GMAIL_REFRESH_TOKEN_REGIONAL` placeholder was added, still needing a real
  value.
- 5 new unit tests (`tests/test_reminder_job_gmail_sender.py`) covering the
  per-sender token selection. Full suite: 48 passed.

**Sender identity finding, resolved (2026-08-10, same day):** Gino filled in
`GMAIL_REFRESH_TOKEN_REGIONAL` in `.env`. A second live test send (via that
exact token, `From: regional@aktivasia.org`) confirmed it **does** arrive as
`regional@aktivasia.org` — that account has the alias verified, unlike
`gino@aktivasia.org`'s account. However, `functions/reminder-job/catalyst-config.json`
had the two token values **swapped**: its `GMAIL_REFRESH_TOKEN` field held
the regional token's value, and `GMAIL_REFRESH_TOKEN_REGIONAL` was still
`FILL_ME_IN` — meaning C1–C6 (which authenticate via `GMAIL_REFRESH_TOKEN`)
would have silently sent using the regional account instead of Gino's, and
P1 (`GMAIL_REFRESH_TOKEN_REGIONAL`) would have failed outright on the
placeholder. Fixed by cross-checking `.env` (which had both values correct
under their right names) against `catalyst-config.json` and correcting the
latter to match. A third live test send (via `GMAIL_REFRESH_TOKEN`, `From:
gino@aktivasia.org`) confirmed that direction is also correct. Both
directions are now live-verified:
- `GMAIL_REFRESH_TOKEN` (`...ZUQxICgYI...`) -> confirmed sends as `gino@aktivasia.org`
- `GMAIL_REFRESH_TOKEN_REGIONAL` (`...671ICgYI...`) -> confirmed sends as `regional@aktivasia.org`

`functions/reminder-job/catalyst-config.json` is now fully filled in and
verified correct — no `FILL_ME_IN` placeholders remain in it.

**Dry-run findings (2026-08-10, against live CRM data):**
- Ran `python functions/reminder-job/reminder.py --dry-run` after fixing two bugs
  found only by actually running it: (1) `checks/*.py`'s bare `from _dates import`
  needs `checks/` on `sys.path`, which Catalyst provides automatically for a
  deployed function but a local `python reminder.py` does not — fixed by adding it
  explicitly in `reminder.py`, harmless no-op under real Catalyst; (2) `crm_auth.py`'s
  module-level `os.environ.get(...)` reads happened at `import crm_fetch` time,
  before `__main__`'s `load_dotenv()` ran — `.env` values were never seen locally,
  causing a Zoho `invalid_client` error. Fixed by moving `load_dotenv()` to the very
  top of `reminder.py`, before any other imports; no-op under Catalyst (no `.env`
  there, env vars are pre-populated by the platform).
- With both fixed, the dry run correctly evaluated all 8 checks against live data:
  C1–C6 and P1 found nothing due today (expected — today isn't the 1st for C1, and
  the others are narrow date windows). **P2 found 46 real Deals** already past their
  6-month deadline (the ~20% of graduated Deals that already have a non-blank
  `Graduate_Date`) — meaning the first real deploy will send 46 P2 emails at once on
  day one, before `tools/backfill_graduate_date.py` even runs (which will surface
  more once the other ~80% get a `Graduate_Date`). Worth a heads-up to participants
  or a staged rollout, Gino's call. Also surfaced pre-existing CRM data-quality gaps
  unrelated to this code (one Deal's email has a `.con` typo; two Deals have a blank
  `First_Name`) — not fixed here, flagging for awareness only.

---

## [2026-08-10] Deploy — Daily CRM Monitor (functions/monitor-job/) — DEPLOYED

`catalyst deploy --only functions:monitor-job` initially failed with
`HTTP Error: 400, Invalid input value for Zip File`. Root cause (found via
`--verbose`, which surfaces the underlying `pip install` log): `requirements.txt`
pinned `zcatalyst-sdk==1.4.0`, but **`1.4.0` is not available for the
`python_3_9` stack's pip** — Catalyst's Python 3.9 interpreter's pip index
only lists up to `1.3.0` for that version (confirmed directly: `python3.9 -m
pip index versions zcatalyst-sdk` → max `1.3.0`; a newer local Python 3.14
interpreter sees `1.4.0` as available, which is what caused the mismatch
during planning — checking a package against the wrong interpreter's pip
gave a false read). With no matching distro, `pip install` produced nothing,
the packaged zip was empty of that dependency, and the server rejected it.
Fixed by pinning `zcatalyst-sdk==1.3.0` (same version `pipeline-job` already
correctly uses). Redeployed successfully.

**Takeaway for future Python Catalyst functions in this repo:** always pin
`zcatalyst-sdk==1.3.0` (not whatever `pip index` shows on a dev machine) —
verify against the `python_3_9` interpreter's own pip if unsure, not a newer
local Python's pip, since availability differs by interpreter/platform tag.

**Cron schedule created 2026-08-10:** `monitor_job_daily` in the Catalyst
console — Recursive, daily 07:00:00, Asia/Manila, target function
`monitor-job`, no function parameters.

**Full manual setup checklist — ALL COMPLETE:**
- [x] `monitor_state` Data Store table (`state_json` text column)
- [x] Gmail OAuth credentials in `functions/monitor-job/catalyst-config.json`
- [x] Deploy `monitor-job` (`catalyst deploy --only functions:monitor-job`)
- [x] Cron schedule: `monitor_job_daily`, daily 07:00 Asia/Manila

**Still open:** trigger one manual run to confirm the baseline digest email
arrives as expected (all 4 sections reporting "baseline run" / no false
backlog flood) before relying on the unattended daily schedule.

---

## [2026-08-10] Fix — monitor-job state storage: 10K column truncation + tie-tracking bugs — RESOLVED

Manual first run (`catalyst functions:execute monitor-job`) surfaced two
serious, compounding bugs, found by actually running against live production
data rather than stopping at "it runs without crashing":

**Bug 1 — silent column truncation.** Catalyst Data Store's `state_json`
Large Text column silently **truncates writes at ~10,000 characters**
instead of rejecting them. `graduate_mismatch.py`'s original design stored a
full "already reported" Deal-ID list (grew to 3,600+ entries on the very
first run) and `new_records.py`'s watermark accumulated one tie-break ID per
null-`Created_Time` record forever (several modules — Solutions, Contacts —
return `Created_Time: null` for many records). Combined state blew past
10,000 chars within the first run, got silently truncated, and every
subsequent `load_state()` correctly detected the resulting invalid JSON and
fell back to empty state — meaning **state never actually persisted across
runs at all**; every run behaved like a fresh baseline. Diagnosed by adding
temporary logging to `state_store.load_state()` and observing
`raw state_json length=10000` with a `JSONDecodeError: Unterminated string`
at that exact boundary.

**Fix:** redesigned all per-check state to be small and bounded by
construction instead of full ID lists:
- `new_records.py`: per-module watermark = single max-`Created_Time` value
  only. Null-`Created_Time` records are counted (not individually tracked)
  once on the baseline run via `null_ts_baseline_count`, then permanently
  ignored after that — an accepted, explicit gap (surfaced in the digest),
  not a silently unbounded set.
- `graduate_mismatch.py`: replaced the full reported-IDs list with a single
  `Modified_Time` watermark (not `Created_Time` — a Deal is created at
  application time but only enters this check's scope later, when it
  transitions to the Graduated stage; `Created_Time` would silently skip
  long-lived Deals that just graduated). Added `Modified_Time` to
  `crm_fetch.DEALS_GRADUATE_CHECK_FIELDS`.
- `six_month_due.py`: removed the `six_month_already_flagged` permanent ID
  set entirely — the existing `last_run_date < six_month_mark <= today`
  date-range check already prevents double-reporting on its own (once a
  mark passes that test, `last_run_date` only ever advances forward, so it
  can't fall in a later window again); the extra set added unbounded growth
  with no correctness benefit.
- `state_store.py`: added a hard `MAX_STATE_JSON_CHARS = 9000` assertion in
  `save_state()` so any future regression fails loudly instead of silently
  corrupting state again; `load_state()`'s parse-failure fallback now logs a
  `[WARN]` instead of failing silently.

**Bug 2 — exact-timestamp tie collisions (found via synthetic testing at
realistic scale before touching production again).** A first-pass fix kept
a capped tie-break ID set per watermark, to dedup records sharing the exact
max timestamp. A synthetic test (3,600 Deals, 128 sharing one exact
`Modified_Time` — realistic after any bulk CRM edit/import) showed any
record beyond the cap gets **incorrectly re-reported as "new" forever**,
since it can never appear in the capped set. Fixed by dropping tie-tracking
entirely in favor of a time-buffer threshold (`modified > last_seen -
buffer`) — cheaper, needs zero per-record state, and a boundary record is at
worst re-examined once, never incorrectly skipped.

**Bug 3 — buffer never advances on static data (also found via synthetic
testing).** The buffer-threshold fix above has its own gap: if a module's
timestamps never advance past a single value again (e.g. a one-time
historical batch, now static — confirmed via a second synthetic run
repeating against unchanged data), the buffered threshold never moves
forward either, so the same batch re-triggers "new" every run, forever.
Fixed by storing the watermark as `(max_dt + buffer)` instead of bare
`max_dt` — the next run's threshold (`stored - buffer`) then exactly equals
this run's `max_dt`, guaranteeing the effective threshold advances by
construction every run, regardless of whether the underlying data changes.
Applied identically to both `new_records.py` and `graduate_mismatch.py`.

**Verification:** after all three fixes, ran `catalyst functions:execute
monitor-job` three times in a row against live production data. Run 1
correctly detected and logged the old corrupted state, reset to baseline.
Runs 2 and 3 both correctly loaded the prior run's saved state
(`baseline_run=False`, `last_run_at` populated) with zero false "new" counts
— state genuinely persists across real runs now, confirmed live, not just
in synthetic tests.

**Lesson for future checks/state design in this job:** any new per-run
state must be O(1) or O(small-bounded), never O(records-ever-seen) — this
table's real limit is much lower than "Large Text" implies, and it fails
silently (truncation, not rejection) rather than loudly. Always test new
state logic against synthetic data at realistic production scale (thousands
of records, including exact-timestamp collisions and totally static
batches) before trusting it against live data.

---

## [2026-08-09] Build — Daily CRM Monitor (functions/monitor-job/) — CODE COMPLETE, MANUAL SETUP PENDING

Built a second, independent Catalyst cron function per Gino's request: a daily
read-only audit + email digest covering 4 checks (see `CLAUDE.md` → "Second
Catalyst Function" section for full detail).

Files added: `functions/monitor-job/{main,monitor,crm_auth,crm_fetch,
state_store,gmail_sender,email_report}.py`, `checks/{new_records,
email_activity,graduate_mismatch,six_month_due}.py`, `catalyst-config.json`,
`catalyst-inputs.json`, `requirements.txt`. Registered in `catalyst.json` →
`functions.targets`.

Design was reviewed by a second Opus pass before implementation, which caught
real bugs in the first draft (broken token-cache-under-load assumption,
noisy exact-equality date matching, a non-gap-proof 6-month window, missing
`catalyst.json` registration). Findings verified and folded into the design
before any code was written — see the approved plan file for the full
before/after.

During implementation, inspected the actual `zcatalyst-sdk==1.4.0` package
source directly (downloaded the wheel; not installed locally) rather than
guess at API shapes, and found the File Store SDK has no "get file by name"
or "list files" call — only `get_file_details(file_id)`, which needs an ID
you don't have. Switched state persistence from File Store (as originally
planned) to Data Store (a single-row table) as a result. Also confirmed live
against the CRM: `Deals/{id}/Emails` response field is `time`/`message_id`,
not `sent_time`; `Funders` is addressed directly (not `CustomModule10`); and
~80% of graduated Deals have blank `Graduate_Date` (COQL sample of 200).

**Manual setup required before first deploy (cannot be done from code):**
- [x] Create `monitor_state` Data Store table in Catalyst console (Cloud
      Scale > Data Store), column `state_json` (text). Done 2026-08-10 —
      table ID `56790000000031384`, confirmed via console screenshot.
- [x] Fill in `GMAIL_CLIENT_ID` / `GMAIL_CLIENT_SECRET` / `GMAIL_REFRESH_TOKEN`
      in `functions/monitor-job/catalyst-config.json`. Done 2026-08-10 — Gino
      re-ran `tools/gmail_auth.py` to generate a fresh token (old one may
      have been stale/revoked) and pasted the new values directly into
      `catalyst-config.json` himself.
- [ ] Set the cron schedule to 7:00 AM Asia/Manila in the Catalyst console
      (same manual-schedule pattern as `pipeline-job` — no schedule is
      stored in any repo file for either function).
- [ ] Deploy and run once manually to confirm the baseline run behaves as
      expected (see plan's Verification Plan section) before relying on the
      daily digest.

---

## [2026-06-09] Deploy — Mentorship Session 1 Feedback form + report (ID) — COMPLETE

Deployed to Cloudflare Pages: https://57c19f44.aktivasia-portal.pages.dev

New files shipped:
- `portal/mentorship-session1-feedback-id.html` — Session 1 feedback intake form
- `portal/js/form-mentorship-session1-feedback-id.js` — form logic
- `portal/mentorship-session1-feedback-report-id.html` — report page
- `portal/js/report-mentorship-session1-feedback-id.js` — report logic

Production URL: https://aktivasia-portal.pages.dev

---

## [2026-05-28] GELP Research Mapping Form Report page — COMPLETE

Features shipped:
- `portal/mentorship-intake-report-id.html` — live report page showing GELP Indonesia participants who have/haven't submitted the Research Mapping intake form
- `portal/js/report-mentorship-intake-id.js` — fetches all GELP deals (no stage filter), parses `Custom_Responses` per question header, renders two-tab table (Answered / Not Answered), XLS export via SheetJS (two sheets)
- Deployed to: https://aktivasia-portal.pages.dev/mentorship-intake-report-id.html

---

## [2026-05-04] Reminder Engine + Admin Page — COMPLETE

Features shipped:
- `tools/reminder_engine.py` — daily scheduler (4 reminder types), `--dry-run` flag
- `tools/gmail_sender.py` — Gmail API sender (gino@aktivasia.org), in-memory token cache
- `tools/gmail_auth.py` — one-time OAuth2 setup script
- `tools/reminder_logic.py` — pure business logic, fully tested (17 tests)
- `tools/email_templates.py` — HTML email builders, fully tested (8 tests)
- `portal/admin.html` + `portal/js/admin.js` — participant stage management (selection / attendance / post-survey tabs)
- `portal/workers/crm-proxy.js` — `PATCH /deals/:id/stage` route added
- `register_reminder_task.bat` — Windows Task Scheduler daily 08:00 trigger
- `data/email_config.json` — country team email lists

Dry-run against live CRM confirmed:
- 164 training plans, 116 trainings, 3865 deals fetched successfully
- 9 due reminders detected (1×R2, 5×R3, 2×R4) — ready to fire after Gmail OAuth setup

CRM changes still needed from Gino (pre-deployment prerequisites):
- [ ] Add `Rejected` picklist value to `Deals.Stage` in Zoho CRM
- [ ] Confirm `Attended Training` spelling is live
- [ ] Enable Gmail API + create OAuth2 credentials → run `python tools/gmail_auth.py`

---

## [2026-03-18] Protocol 0 — Initialization

**Status:** COMPLETE

Actions taken:
- Created project directory: `g:\My Drive\10 Projects\60 Claude\aa-ecosystem\`
- Scaffolded full directory structure: `architecture/`, `tools/`, `data/`, `portal/`, `.tmp/`
- Created: `claude.md`, `task_plan.md`, `findings.md`, `progress.md`, `.env.example`, `requirements.txt`, `.gitignore`

Discovery Questions answered by Gino:
- North Star: 5 portals (PK, PH, KR, ID, Backbone) × 4 reports each
- CRM module API names confirmed
- Read-only rule on CRM established
- WhatsApp/Twilio dropped from scope
- Portal style: follow aktivasia.pages.dev design system

**Next:** Phase 2 — populate `.env` with Zoho CRM credentials, then run `verify_crm.py`

---

## [2026-03-18] Phase 2 — Link: COMPLETE

**Status:** ALL CHECKS PASSED

Actions taken:
- OAuth token refresh working (Zoho IN datacenter)
- 70 CRM modules listed; all 6 pipeline modules confirmed present
- 204 Deals fields confirmed; saved to `.tmp/deals_fields.json`
- 64 Solutions fields confirmed; saved to `.tmp/solutions_fields.json`
- Sample Deal and Training records fetched via REST GET

Key findings:
- COQL (`POST /coql`) blocked by scope despite per-module READ scopes — pipeline will use paginated REST GET (`per_page=200&page=N`) instead
- Country filter confirmed: `Deal.Training_Applied (lookup) → Solutions.Organised_By`
- All field API names confirmed and documented in `claude.md`
- `ZohoCRM.settings.READ` + per-module `READ` scopes sufficient for full pipeline

**Next:** Phase 3 — build pipeline tools (crm_auth.py, crm_extract.py, transform.py, data_writer.py, orchestrator.py)

---

## [2026-03-18] Phase 3 — Architecture: COMPLETE

**Status:** All pipeline tools written

Tools created:
- `tools/crm_auth.py` — OAuth token manager (cache + refresh)
- `tools/crm_extract.py` — paginated REST GET for Deals, Solutions, Products, Accounts → `.tmp/`
- `tools/transform.py` — all 4 report aggregations per portal; country routing via Solutions.Organised_By
- `tools/data_writer.py` — merges 5 portal payloads → `data/dashboard_data.json`
- `tools/orchestrator.py` — pipeline runner with `--portal` and `--skip-extract` flags

Key architecture decisions:
- Uses REST GET pagination (`per_page=200&page=N`) not COQL (COQL requires broader scope)
- Country resolution: `Deal.Training_Applied.id` → `solutions_by_id[id].Organised_By` → portal key
- Backbone portal processes `Organised_By=Regional` deals + aggregates per-country totals
- 6M eval completion: any non-null 6M impact field on a Graduated/Post Eval Completed deal

**Next:** Run `python tools/orchestrator.py --portal PH` to test with real data, then Phase 4 — HTML portal

---
[2026-03-18 12:47:13 UTC] Pipeline started. portal=PH skip_extract=False
[2026-03-18 12:47:24 UTC]   [FAIL] Extract failed: 400 Client Error:  for url: https://www.zohoapis.in/crm/v8/Deals?fields=id%2CDeal_Name%2CStage%2CGraduate_Date%2CTraining_Applied%2CTraining_Type_Applied%2CAccount_Name%2CGender%2CDate_of_Birth%2CCity_Province%2CA_Pre_Training_Strategy_Buildings%2CA_Post_Training_Strategy_Building%2CB_Strategy_Tactics_6%2CB_Pre_Training_Building_Communication%2CB_Post_Training_Building_Communication%2CC_Communication_Strategy_6%2CC_Pre_Training_Confident_facilitator%2CC_Post_Training_Confident_facilitator%2CD_Facilitating_Workshops_Meetings_6%2CD_Pre_Training_Confident_connector%2CD_Post_Training_Confident_connector%2CE_Building_Connections_6%2CBest_aspect_of_the_workshop%2CSum_up_what_you_learned_at_our_training%2CAction_Plans_in_the_next_3_months%2CImprovement_Suggestion_for_next_time%2CSuggestions_in_the_next_workshop%2CWillingness_to_provide_a_testimonial%2CHow_has_the_training_impacted_your_campaigning%2CHave_you_applied_the_training_to_run_more_effectiv%2CI_ve_got_a_new_or_better_job_in_campaigning%2CI_ve_done_more_campaigning%2CI_ve_been_able_to_raise_more_funds_for_my_campaign%2CI_ve_built_connections_to_support_my_campaign%2CI_ve_got_more_people_supporting_my_campaign%2CMy_campaign_has_achieved_some_objectives_and_goals%2CWhat_you_shared_the_content_or_topics%2CI_ve_stayed_connected_with_campaigners%2CI_ve_trained_others_to_run_effective_campaigns%2CI_ve_shared_my_learnings_with_others%2CAre_you_interested_in_reconnecting_with_AktivAsia%2CKnow_someone_who_could_gain_from_our_training%2CWhat_s_alive_in_your_campaign_work_now%2CTestimonial_for_us_on_how_the_training%2CAnything_else_you_d_like_to_share_or_ask%2CNeed_support_from_AktivAsia%2CKey_focus_for_our_national_local_trainings%2CShared_learnings_with_how_many_people&per_page=200&page=11
[2026-03-18 12:48:27 UTC] Pipeline started. portal=PH skip_extract=False
[2026-03-18 12:48:48 UTC]   Extracted Deals: 3842 records
[2026-03-18 12:48:48 UTC]   Extracted Solutions: 110 records
[2026-03-18 12:48:48 UTC]   Extracted Products: 4 records
[2026-03-18 12:48:48 UTC]   Extracted Accounts: 2232 records
[2026-03-18 12:48:48 UTC]   Transformed PH: applicants=667 graduates=0
[2026-03-18 12:48:48 UTC] Pipeline complete in 20s
[2026-03-18 13:01:38 UTC] Pipeline started. portal=PH skip_extract=True
[2026-03-18 13:01:38 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 13:01:38 UTC] Pipeline complete in 0s
[2026-03-18 13:02:15 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 13:02:16 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 13:02:16 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 13:02:16 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 13:02:16 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 13:02:16 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 13:02:16 UTC]   dashboard_data.json written (749.6 KB)
[2026-03-18 13:02:16 UTC] Pipeline complete in 0s
[2026-03-18 13:04:14 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 13:04:14 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 13:04:14 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 13:04:14 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 13:04:14 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 13:04:14 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 13:04:14 UTC]   dashboard_data.json written (752.5 KB)
[2026-03-18 13:04:14 UTC] Pipeline complete in 0s
[2026-03-18 14:11:30 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 14:11:46 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 14:11:46 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 14:11:46 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 14:11:46 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 14:11:46 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 14:11:46 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 14:11:47 UTC]   dashboard_data.json written (806.3 KB)
[2026-03-18 14:11:47 UTC] Pipeline complete in 0s
[2026-03-18 14:19:29 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-18 14:19:54 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-18 14:22:41 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-18 14:25:57 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-18 14:29:33 UTC]   Extracted Deals: 3842 records
[2026-03-18 14:29:33 UTC]   Extracted Solutions: 110 records
[2026-03-18 14:29:33 UTC]   Extracted Products: 4 records
[2026-03-18 14:29:33 UTC]   Extracted Accounts: 2232 records
[2026-03-18 14:29:33 UTC]   Extracted Forms: 6 records
[2026-03-18 14:29:34 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 14:29:34 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 14:29:34 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 14:29:34 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 14:29:34 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 14:29:34 UTC]   dashboard_data.json written (806.3 KB)
[2026-03-18 14:29:34 UTC] Pipeline complete in 580s
[2026-03-18 14:31:53 UTC]   [FAIL] Extract failed: 'charmap' codec can't encode character '\u2192' in position 1: character maps to <undefined>
[2026-03-18 14:32:24 UTC]   Extracted Deals: 3842 records
[2026-03-18 14:32:24 UTC]   Extracted Solutions: 110 records
[2026-03-18 14:32:24 UTC]   Extracted Products: 4 records
[2026-03-18 14:32:24 UTC]   Extracted Accounts: 2232 records
[2026-03-18 14:32:24 UTC]   Extracted Forms: 6 records
[2026-03-18 14:32:24 UTC]   [FAIL] Transform failed: [Errno 22] Invalid argument
[2026-03-18 14:34:08 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-18 14:42:16 UTC]   Extracted Deals: 3842 records
[2026-03-18 14:42:16 UTC]   Extracted Solutions: 110 records
[2026-03-18 14:42:16 UTC]   Extracted Products: 4 records
[2026-03-18 14:42:16 UTC]   Extracted Accounts: 2232 records
[2026-03-18 14:42:16 UTC]   Extracted Forms: 6 records
[2026-03-18 14:42:17 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 14:42:17 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 14:42:17 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 14:42:17 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 14:42:17 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 14:42:17 UTC]   dashboard_data.json written (806.3 KB)
[2026-03-18 14:42:17 UTC] Pipeline complete in 488s
[2026-03-18 14:50:27 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 14:50:27 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 14:50:27 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 14:50:27 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 14:50:27 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 14:50:27 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 14:50:27 UTC]   dashboard_data.json written (806.3 KB)
[2026-03-18 14:50:27 UTC] Pipeline complete in 0s
[2026-03-18 14:52:05 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 14:52:06 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 14:52:06 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 14:52:06 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 14:52:06 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 14:52:06 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 14:52:06 UTC]   dashboard_data.json written (807.2 KB)
[2026-03-18 14:52:06 UTC] Pipeline complete in 0s
[2026-03-18 15:50:04 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 15:50:04 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 15:50:04 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 15:50:04 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 15:50:04 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 15:50:04 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 15:50:05 UTC]   dashboard_data.json written (1275.3 KB)
[2026-03-18 15:50:05 UTC] Pipeline complete in 0s
[2026-03-18 15:54:54 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 15:54:55 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 15:54:55 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 15:54:55 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 15:54:55 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 15:54:55 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 15:54:55 UTC]   dashboard_data.json written (1275.3 KB)
[2026-03-18 15:54:55 UTC] Pipeline complete in 0s
[2026-03-18 15:58:18 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-18 15:58:18 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-18 15:58:18 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-18 15:58:18 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-18 15:58:18 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-18 15:58:18 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-18 15:58:18 UTC]   dashboard_data.json written (1275.3 KB)
[2026-03-18 15:58:18 UTC] Pipeline complete in 0s
[2026-03-21 12:50:55 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-21 12:51:18 UTC]   Extracted Deals: 3842 records
[2026-03-21 12:51:18 UTC]   Extracted Solutions: 110 records
[2026-03-21 12:51:18 UTC]   Extracted Products: 4 records
[2026-03-21 12:51:18 UTC]   Extracted Accounts: 2232 records
[2026-03-21 12:51:18 UTC]   Extracted Forms: 6 records
[2026-03-21 12:51:18 UTC]   Extracted Training_Plans: 164 records
[2026-03-21 12:51:18 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-21 12:51:18 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-21 12:51:18 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-21 12:51:19 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-21 12:51:19 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-21 12:51:19 UTC]   dashboard_data.json written (1275.3 KB)
[2026-03-21 12:51:19 UTC] Pipeline complete in 24s
[2026-03-21 12:52:13 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-03-21 12:52:13 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-21 12:52:13 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-21 12:52:13 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-21 12:52:13 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-21 12:52:13 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-21 12:52:13 UTC]   dashboard_data.json written (1325.6 KB)
[2026-03-21 12:52:13 UTC] Pipeline complete in 0s
[2026-03-21 13:57:06 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-03-21 14:06:31 UTC]   Extracted Deals: 3842 records
[2026-03-21 14:06:31 UTC]   Extracted Solutions: 110 records
[2026-03-21 14:06:31 UTC]   Extracted Products: 4 records
[2026-03-21 14:06:31 UTC]   Extracted Accounts: 2232 records
[2026-03-21 14:06:31 UTC]   Extracted Forms: 6 records
[2026-03-21 14:06:31 UTC]   Extracted Training_Plans: 164 records
[2026-03-21 14:06:32 UTC]   Transformed PH: applicants=667 graduates=514
[2026-03-21 14:06:32 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-03-21 14:06:32 UTC]   Transformed KR: applicants=188 graduates=164
[2026-03-21 14:06:32 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-03-21 14:06:32 UTC]   Transformed backbone: applicants=344 graduates=192
[2026-03-21 14:06:32 UTC]   dashboard_data.json written (1509.3 KB)
[2026-03-21 14:06:32 UTC] Pipeline complete in 566s
[2026-05-04 14:31:14 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-04 14:31:38 UTC]   Extracted Deals: 3865 records
[2026-05-04 14:31:38 UTC]   Extracted Solutions: 116 records
[2026-05-04 14:31:38 UTC]   Extracted Products: 4 records
[2026-05-04 14:31:38 UTC]   Extracted Accounts: 2141 records
[2026-05-04 14:31:38 UTC]   Extracted Forms: 7 records
[2026-05-04 14:31:38 UTC]   Extracted Training_Plans: 164 records
[2026-05-04 14:31:39 UTC]   Transformed PH: applicants=689 graduates=518
[2026-05-04 14:31:39 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-04 14:31:39 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-04 14:31:39 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-05-04 14:31:39 UTC]   Transformed backbone: applicants=345 graduates=191
[2026-05-04 14:31:39 UTC]   dashboard_data.json written (1756.1 KB)
[2026-05-04 14:31:39 UTC] Pipeline complete in 25s
[2026-05-04 14:35:49 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-04 14:36:11 UTC]   Extracted Deals: 3865 records
[2026-05-04 14:36:11 UTC]   Extracted Solutions: 116 records
[2026-05-04 14:36:11 UTC]   Extracted Products: 4 records
[2026-05-04 14:36:11 UTC]   Extracted Accounts: 2141 records
[2026-05-04 14:36:11 UTC]   Extracted Forms: 7 records
[2026-05-04 14:36:11 UTC]   Extracted Training_Plans: 164 records
[2026-05-04 14:36:11 UTC]   Transformed PH: applicants=689 graduates=518
[2026-05-04 14:36:11 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-04 14:36:11 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-04 14:36:11 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-05-04 14:36:11 UTC]   Transformed backbone: applicants=345 graduates=191
[2026-05-04 14:36:12 UTC]   dashboard_data.json written (1756.1 KB)
[2026-05-04 14:36:12 UTC] Pipeline complete in 22s
[2026-05-05 04:26:53 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-05 04:27:15 UTC]   Extracted Deals: 3865 records
[2026-05-05 04:27:15 UTC]   Extracted Solutions: 116 records
[2026-05-05 04:27:15 UTC]   Extracted Products: 4 records
[2026-05-05 04:27:15 UTC]   Extracted Accounts: 2141 records
[2026-05-05 04:27:15 UTC]   Extracted Forms: 7 records
[2026-05-05 04:27:15 UTC]   Extracted Training_Plans: 164 records
[2026-05-05 04:27:15 UTC]   Transformed PH: applicants=689 graduates=518
[2026-05-05 04:27:15 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-05 04:27:15 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-05 04:27:15 UTC]   Transformed ID: applicants=1635 graduates=663
[2026-05-05 04:27:15 UTC]   Transformed backbone: applicants=345 graduates=192
[2026-05-05 04:27:15 UTC]   dashboard_data.json written (1756.1 KB)
[2026-05-05 04:27:15 UTC] Pipeline complete in 22s
[2026-05-12 13:25:52 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-12 13:26:14 UTC]   Extracted Deals: 3881 records
[2026-05-12 13:26:14 UTC]   Extracted Solutions: 116 records
[2026-05-12 13:26:14 UTC]   Extracted Products: 4 records
[2026-05-12 13:26:14 UTC]   Extracted Accounts: 2141 records
[2026-05-12 13:26:14 UTC]   Extracted Forms: 8 records
[2026-05-12 13:26:14 UTC]   Extracted Training_Plans: 167 records
[2026-05-12 13:26:14 UTC]   Transformed PH: applicants=688 graduates=518
[2026-05-12 13:26:14 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-12 13:26:14 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-12 13:26:14 UTC]   Transformed ID: applicants=1651 graduates=680
[2026-05-12 13:26:14 UTC]   Transformed backbone: applicants=345 graduates=193
[2026-05-12 13:26:14 UTC]   dashboard_data.json written (1834.4 KB)
[2026-05-12 13:26:14 UTC] Pipeline complete in 22s
[2026-05-12 13:34:43 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-12 13:35:01 UTC]   Extracted Deals: 3881 records
[2026-05-12 13:35:01 UTC]   Extracted Solutions: 116 records
[2026-05-12 13:35:01 UTC]   Extracted Products: 4 records
[2026-05-12 13:35:01 UTC]   Extracted Accounts: 2141 records
[2026-05-12 13:35:01 UTC]   Extracted Forms: 8 records
[2026-05-12 13:35:01 UTC]   Extracted Training_Plans: 167 records
[2026-05-12 13:35:01 UTC]   Transformed PH: applicants=688 graduates=518
[2026-05-12 13:35:01 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-12 13:35:01 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-12 13:35:01 UTC]   Transformed ID: applicants=1651 graduates=680
[2026-05-12 13:35:01 UTC]   Transformed backbone: applicants=345 graduates=193
[2026-05-12 13:35:01 UTC]   dashboard_data.json written (1834.4 KB)
[2026-05-12 13:35:01 UTC] Pipeline complete in 18s
[2026-05-12 13:48:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-12 13:48:43 UTC]   Extracted Deals: 3881 records
[2026-05-12 13:48:43 UTC]   Extracted Solutions: 116 records
[2026-05-12 13:48:43 UTC]   Extracted Products: 4 records
[2026-05-12 13:48:43 UTC]   Extracted Accounts: 2141 records
[2026-05-12 13:48:43 UTC]   Extracted Forms: 8 records
[2026-05-12 13:48:43 UTC]   Extracted Training_Plans: 167 records
[2026-05-12 13:48:44 UTC]   Transformed PH: applicants=688 graduates=518
[2026-05-12 13:48:44 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-12 13:48:44 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-12 13:48:44 UTC]   Transformed ID: applicants=1651 graduates=680
[2026-05-12 13:48:44 UTC]   Transformed backbone: applicants=345 graduates=193
[2026-05-12 13:48:44 UTC]   dashboard_data.json written (1834.4 KB)
[2026-05-12 13:48:44 UTC] Pipeline complete in 19s
[2026-05-12 13:57:15 UTC] Pipeline started. portal=ALL skip_extract=True
[2026-05-12 13:57:15 UTC]   Transformed PH: applicants=688 graduates=518
[2026-05-12 13:57:15 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-12 13:57:15 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-12 13:57:15 UTC]   Transformed ID: applicants=1651 graduates=680
[2026-05-12 13:57:15 UTC]   Transformed backbone: applicants=345 graduates=193
[2026-05-12 13:57:15 UTC]   dashboard_data.json written (1884.6 KB)
[2026-05-12 13:57:15 UTC]   dashboard_data.json synced to portal/data/
[2026-05-12 13:57:15 UTC] Pipeline complete in 0s
[2026-05-18 00:51:27 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-05-18 00:51:53 UTC]   Extracted Deals: 3881 records
[2026-05-18 00:51:53 UTC]   Extracted Solutions: 116 records
[2026-05-18 00:51:53 UTC]   Extracted Products: 4 records
[2026-05-18 00:51:53 UTC]   Extracted Accounts: 2141 records
[2026-05-18 00:51:53 UTC]   Extracted Forms: 8 records
[2026-05-18 00:51:53 UTC]   Extracted Training_Plans: 167 records
[2026-05-18 00:51:54 UTC]   Transformed PH: applicants=688 graduates=518
[2026-05-18 00:51:54 UTC]   Transformed PK: applicants=1008 graduates=281
[2026-05-18 00:51:54 UTC]   Transformed KR: applicants=188 graduates=164
[2026-05-18 00:51:54 UTC]   Transformed ID: applicants=1651 graduates=680
[2026-05-18 00:51:54 UTC]   Transformed backbone: applicants=345 graduates=193
[2026-05-18 00:51:54 UTC]   dashboard_data.json written (1884.6 KB)
[2026-05-18 00:51:54 UTC]   dashboard_data.json synced to portal/data/
[2026-05-18 00:51:54 UTC] Pipeline complete in 26s
[2026-06-08 16:44:05 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-08 16:44:53 UTC]   Extracted Deals: 3986 records
[2026-06-08 16:44:53 UTC]   Extracted Solutions: 120 records
[2026-06-08 16:44:53 UTC]   Extracted Products: 4 records
[2026-06-08 16:44:53 UTC]   Extracted Accounts: 2223 records
[2026-06-08 16:44:53 UTC]   Extracted Forms: 24 records
[2026-06-08 16:44:53 UTC]   Extracted Training_Plans: 167 records
[2026-06-08 16:44:53 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-08 16:44:53 UTC]   Transformed PK: applicants=1070 graduates=281
[2026-06-08 16:44:53 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-08 16:44:53 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-08 16:44:53 UTC]   Transformed backbone: applicants=355 graduates=193
[2026-06-08 16:44:53 UTC]   dashboard_data.json written (1923.0 KB)
[2026-06-08 16:44:53 UTC]   dashboard_data.json synced to portal/data/
[2026-06-08 16:44:53 UTC] Pipeline complete in 48s
[2026-06-08 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-08 22:00:30 UTC]   Extracted Deals: 3986 records
[2026-06-08 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-08 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-08 22:00:30 UTC]   Extracted Accounts: 2223 records
[2026-06-08 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-08 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-08 22:00:30 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-08 22:00:30 UTC]   Transformed PK: applicants=1070 graduates=281
[2026-06-08 22:00:30 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-08 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-08 22:00:30 UTC]   Transformed backbone: applicants=355 graduates=193
[2026-06-08 22:00:30 UTC]   dashboard_data.json written (1923.0 KB)
[2026-06-08 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-06-08 22:00:30 UTC] Pipeline complete in 27s
[2026-06-09 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-09 22:00:30 UTC]   Extracted Deals: 3986 records
[2026-06-09 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-09 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-09 22:00:30 UTC]   Extracted Accounts: 2223 records
[2026-06-09 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-09 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-09 22:00:30 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-09 22:00:30 UTC]   Transformed PK: applicants=1070 graduates=281
[2026-06-09 22:00:30 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-09 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-09 22:00:30 UTC]   Transformed backbone: applicants=355 graduates=193
[2026-06-09 22:00:31 UTC]   dashboard_data.json written (1923.0 KB)
[2026-06-09 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-06-09 22:00:31 UTC] Pipeline complete in 28s
[2026-06-11 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-11 22:00:29 UTC]   Extracted Deals: 3989 records
[2026-06-11 22:00:29 UTC]   Extracted Solutions: 120 records
[2026-06-11 22:00:29 UTC]   Extracted Products: 4 records
[2026-06-11 22:00:29 UTC]   Extracted Accounts: 2225 records
[2026-06-11 22:00:29 UTC]   Extracted Forms: 24 records
[2026-06-11 22:00:29 UTC]   Extracted Training_Plans: 167 records
[2026-06-11 22:00:29 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-11 22:00:29 UTC]   Transformed PK: applicants=1070 graduates=281
[2026-06-11 22:00:29 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-11 22:00:29 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-11 22:00:29 UTC]   Transformed backbone: applicants=358 graduates=194
[2026-06-11 22:00:29 UTC]   dashboard_data.json written (1924.6 KB)
[2026-06-11 22:00:29 UTC]   dashboard_data.json synced to portal/data/
[2026-06-11 22:00:29 UTC] Pipeline complete in 27s
[2026-06-12 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-12 22:00:30 UTC]   Extracted Deals: 4016 records
[2026-06-12 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-12 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-12 22:00:30 UTC]   Extracted Accounts: 2225 records
[2026-06-12 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-12 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-12 22:00:30 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-12 22:00:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-12 22:00:30 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-12 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-12 22:00:30 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-12 22:00:30 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-12 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-06-12 22:00:30 UTC] Pipeline complete in 28s
[2026-06-14 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-14 22:00:30 UTC]   Extracted Deals: 4016 records
[2026-06-14 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-14 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-14 22:00:30 UTC]   Extracted Accounts: 2225 records
[2026-06-14 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-14 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-14 22:00:30 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-14 22:00:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-14 22:00:30 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-14 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-14 22:00:30 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-14 22:00:30 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-14 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-06-14 22:00:30 UTC] Pipeline complete in 28s
[2026-06-23 22:00:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-23 22:00:31 UTC]   Extracted Deals: 4016 records
[2026-06-23 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-06-23 22:00:31 UTC]   Extracted Products: 4 records
[2026-06-23 22:00:31 UTC]   Extracted Accounts: 2226 records
[2026-06-23 22:00:31 UTC]   Extracted Forms: 24 records
[2026-06-23 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-06-23 22:00:31 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-23 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-23 22:00:31 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-23 22:00:31 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-23 22:00:31 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-23 22:00:31 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-23 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-06-23 22:00:31 UTC] Pipeline complete in 28s
[2026-06-24 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-24 22:00:31 UTC]   Extracted Deals: 4016 records
[2026-06-24 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-06-24 22:00:31 UTC]   Extracted Products: 4 records
[2026-06-24 22:00:31 UTC]   Extracted Accounts: 2226 records
[2026-06-24 22:00:31 UTC]   Extracted Forms: 24 records
[2026-06-24 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-06-24 22:00:31 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-24 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-24 22:00:31 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-24 22:00:31 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-24 22:00:31 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-24 22:00:31 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-24 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-06-24 22:00:31 UTC] Pipeline complete in 29s
[2026-06-25 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-25 22:00:31 UTC]   Extracted Deals: 4016 records
[2026-06-25 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-06-25 22:00:31 UTC]   Extracted Products: 4 records
[2026-06-25 22:00:31 UTC]   Extracted Accounts: 2226 records
[2026-06-25 22:00:31 UTC]   Extracted Forms: 24 records
[2026-06-25 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-06-25 22:00:31 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-25 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-25 22:00:31 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-25 22:00:31 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-25 22:00:31 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-25 22:00:31 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-25 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-06-25 22:00:31 UTC] Pipeline complete in 29s
[2026-06-27 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-27 22:00:33 UTC]   Extracted Deals: 4016 records
[2026-06-27 22:00:33 UTC]   Extracted Solutions: 120 records
[2026-06-27 22:00:33 UTC]   Extracted Products: 4 records
[2026-06-27 22:00:33 UTC]   Extracted Accounts: 2226 records
[2026-06-27 22:00:33 UTC]   Extracted Forms: 24 records
[2026-06-27 22:00:33 UTC]   Extracted Training_Plans: 167 records
[2026-06-27 22:00:33 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-27 22:00:33 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-27 22:00:33 UTC]   Transformed KR: applicants=188 graduates=164
[2026-06-27 22:00:33 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-27 22:00:33 UTC]   Transformed backbone: applicants=358 graduates=197
[2026-06-27 22:00:33 UTC]   dashboard_data.json written (1929.6 KB)
[2026-06-27 22:00:33 UTC]   dashboard_data.json synced to portal/data/
[2026-06-27 22:00:33 UTC] Pipeline complete in 30s
[2026-06-28 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-28 22:00:31 UTC]   Extracted Deals: 4043 records
[2026-06-28 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-06-28 22:00:31 UTC]   Extracted Products: 4 records
[2026-06-28 22:00:31 UTC]   Extracted Accounts: 2237 records
[2026-06-28 22:00:31 UTC]   Extracted Forms: 24 records
[2026-06-28 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-06-28 22:00:31 UTC]   Transformed PH: applicants=688 graduates=518
[2026-06-28 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-28 22:00:31 UTC]   Transformed KR: applicants=200 graduates=164
[2026-06-28 22:00:31 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-28 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-06-28 22:00:31 UTC]   dashboard_data.json written (1961.0 KB)
[2026-06-28 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-06-28 22:00:31 UTC] Pipeline complete in 29s
[2026-06-29 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-29 22:00:30 UTC]   Extracted Deals: 4043 records
[2026-06-29 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-29 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-29 22:00:30 UTC]   Extracted Accounts: 2237 records
[2026-06-29 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-29 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-29 22:00:30 UTC]   Transformed PH: applicants=688 graduates=520
[2026-06-29 22:00:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-29 22:00:30 UTC]   Transformed KR: applicants=200 graduates=166
[2026-06-29 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-29 22:00:30 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-06-29 22:00:30 UTC]   dashboard_data.json written (1961.0 KB)
[2026-06-29 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-06-29 22:00:30 UTC] Pipeline complete in 28s
[2026-06-30 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-06-30 22:00:30 UTC]   Extracted Deals: 4043 records
[2026-06-30 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-06-30 22:00:30 UTC]   Extracted Products: 4 records
[2026-06-30 22:00:30 UTC]   Extracted Accounts: 2237 records
[2026-06-30 22:00:30 UTC]   Extracted Forms: 24 records
[2026-06-30 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-06-30 22:00:30 UTC]   Transformed PH: applicants=688 graduates=520
[2026-06-30 22:00:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-06-30 22:00:30 UTC]   Transformed KR: applicants=200 graduates=166
[2026-06-30 22:00:30 UTC]   Transformed ID: applicants=1684 graduates=713
[2026-06-30 22:00:30 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-06-30 22:00:30 UTC]   dashboard_data.json written (1961.0 KB)
[2026-06-30 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-06-30 22:00:30 UTC] Pipeline complete in 28s
[2026-07-01 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-01 22:00:29 UTC]   Extracted Deals: 4107 records
[2026-07-01 22:00:29 UTC]   Extracted Solutions: 120 records
[2026-07-01 22:00:29 UTC]   Extracted Products: 4 records
[2026-07-01 22:00:29 UTC]   Extracted Accounts: 2247 records
[2026-07-01 22:00:29 UTC]   Extracted Forms: 24 records
[2026-07-01 22:00:29 UTC]   Extracted Training_Plans: 167 records
[2026-07-01 22:00:29 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-01 22:00:29 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-01 22:00:29 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-01 22:00:29 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-01 22:00:29 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-01 22:00:29 UTC]   dashboard_data.json written (1945.3 KB)
[2026-07-01 22:00:29 UTC]   dashboard_data.json synced to portal/data/
[2026-07-01 22:00:29 UTC] Pipeline complete in 28s
[2026-07-02 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-02 22:00:31 UTC]   Extracted Deals: 4107 records
[2026-07-02 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-07-02 22:00:31 UTC]   Extracted Products: 4 records
[2026-07-02 22:00:31 UTC]   Extracted Accounts: 2247 records
[2026-07-02 22:00:31 UTC]   Extracted Forms: 24 records
[2026-07-02 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-07-02 22:00:31 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-02 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-02 22:00:31 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-02 22:00:31 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-02 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-02 22:00:31 UTC]   dashboard_data.json written (1945.3 KB)
[2026-07-02 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-07-02 22:00:31 UTC] Pipeline complete in 29s
[2026-07-03 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-03 22:00:31 UTC]   Extracted Deals: 4107 records
[2026-07-03 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-07-03 22:00:31 UTC]   Extracted Products: 4 records
[2026-07-03 22:00:31 UTC]   Extracted Accounts: 2247 records
[2026-07-03 22:00:31 UTC]   Extracted Forms: 24 records
[2026-07-03 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-07-03 22:00:31 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-03 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-03 22:00:31 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-03 22:00:31 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-03 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-03 22:00:31 UTC]   dashboard_data.json written (1945.3 KB)
[2026-07-03 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-07-03 22:00:31 UTC] Pipeline complete in 30s
[2026-07-04 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-04 22:00:31 UTC]   Extracted Deals: 4107 records
[2026-07-04 22:00:31 UTC]   Extracted Solutions: 120 records
[2026-07-04 22:00:31 UTC]   Extracted Products: 4 records
[2026-07-04 22:00:31 UTC]   Extracted Accounts: 2247 records
[2026-07-04 22:00:31 UTC]   Extracted Forms: 24 records
[2026-07-04 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-07-04 22:00:31 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-04 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-04 22:00:31 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-04 22:00:31 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-04 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-04 22:00:31 UTC]   dashboard_data.json written (1945.3 KB)
[2026-07-04 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-07-04 22:00:31 UTC] Pipeline complete in 29s
[2026-07-05 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-05 22:00:30 UTC]   Extracted Deals: 4107 records
[2026-07-05 22:00:30 UTC]   Extracted Solutions: 120 records
[2026-07-05 22:00:30 UTC]   Extracted Products: 4 records
[2026-07-05 22:00:30 UTC]   Extracted Accounts: 2247 records
[2026-07-05 22:00:30 UTC]   Extracted Forms: 24 records
[2026-07-05 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-07-05 22:00:31 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-05 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-05 22:00:31 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-05 22:00:31 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-05 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-05 22:00:31 UTC]   dashboard_data.json written (1945.3 KB)
[2026-07-05 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-07-05 22:00:31 UTC] Pipeline complete in 29s
[2026-07-06 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-06 22:00:31 UTC]   Extracted Deals: 4107 records
[2026-07-06 22:00:31 UTC]   Extracted Solutions: 121 records
[2026-07-06 22:00:31 UTC]   Extracted Products: 4 records
[2026-07-06 22:00:31 UTC]   Extracted Accounts: 2247 records
[2026-07-06 22:00:31 UTC]   Extracted Forms: 24 records
[2026-07-06 22:00:31 UTC]   Extracted Training_Plans: 167 records
[2026-07-06 22:00:31 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-06 22:00:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-06 22:00:31 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-06 22:00:31 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-06 22:00:31 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-06 22:00:31 UTC]   dashboard_data.json written (1946.3 KB)
[2026-07-06 22:00:31 UTC]   dashboard_data.json synced to portal/data/
[2026-07-06 22:00:31 UTC] Pipeline complete in 29s
[2026-07-07 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-07 22:00:27 UTC]   Extracted Deals: 4107 records
[2026-07-07 22:00:27 UTC]   Extracted Solutions: 121 records
[2026-07-07 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-07 22:00:27 UTC]   Extracted Accounts: 2249 records
[2026-07-07 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-07 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-07 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-07 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-07 22:00:27 UTC]   Transformed KR: applicants=200 graduates=165
[2026-07-07 22:00:27 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-07 22:00:27 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-07 22:00:27 UTC]   dashboard_data.json written (1945.7 KB)
[2026-07-07 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-07 22:00:27 UTC] Pipeline complete in 26s
[2026-07-08 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-08 22:00:27 UTC]   Extracted Deals: 4106 records
[2026-07-08 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-08 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-08 22:00:27 UTC]   Extracted Accounts: 2250 records
[2026-07-08 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-08 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-08 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-08 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-08 22:00:28 UTC]   Transformed KR: applicants=200 graduates=165
[2026-07-08 22:00:28 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-08 22:00:28 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-08 22:00:28 UTC]   dashboard_data.json written (1946.6 KB)
[2026-07-08 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-08 22:00:28 UTC] Pipeline complete in 26s
[2026-07-09 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-09 22:00:27 UTC]   Extracted Deals: 4106 records
[2026-07-09 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-09 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-09 22:00:27 UTC]   Extracted Accounts: 2250 records
[2026-07-09 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-09 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-09 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-09 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-09 22:00:27 UTC]   Transformed KR: applicants=200 graduates=166
[2026-07-09 22:00:27 UTC]   Transformed ID: applicants=1670 graduates=699
[2026-07-09 22:00:27 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-09 22:00:27 UTC]   dashboard_data.json written (1949.0 KB)
[2026-07-09 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-09 22:00:27 UTC] Pipeline complete in 25s
[2026-07-10 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-10 22:00:27 UTC]   Extracted Deals: 4109 records
[2026-07-10 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-10 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-10 22:00:27 UTC]   Extracted Accounts: 2252 records
[2026-07-10 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-10 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-10 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-10 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-10 22:00:27 UTC]   Transformed KR: applicants=200 graduates=173
[2026-07-10 22:00:27 UTC]   Transformed ID: applicants=1673 graduates=699
[2026-07-10 22:00:27 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-10 22:00:27 UTC]   dashboard_data.json written (1967.6 KB)
[2026-07-10 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-10 22:00:27 UTC] Pipeline complete in 25s
[2026-07-12 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-12 22:00:27 UTC]   Extracted Deals: 4111 records
[2026-07-12 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-12 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-12 22:00:27 UTC]   Extracted Accounts: 2253 records
[2026-07-12 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-12 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-12 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-12 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-12 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-12 22:00:27 UTC]   Transformed ID: applicants=1675 graduates=698
[2026-07-12 22:00:27 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-12 22:00:27 UTC]   dashboard_data.json written (1972.5 KB)
[2026-07-12 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-12 22:00:27 UTC] Pipeline complete in 25s
[2026-07-13 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-13 22:00:28 UTC]   Extracted Deals: 4113 records
[2026-07-13 22:00:28 UTC]   Extracted Solutions: 122 records
[2026-07-13 22:00:28 UTC]   Extracted Products: 4 records
[2026-07-13 22:00:28 UTC]   Extracted Accounts: 2255 records
[2026-07-13 22:00:28 UTC]   Extracted Forms: 24 records
[2026-07-13 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-07-13 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-13 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-13 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-13 22:00:28 UTC]   Transformed ID: applicants=1677 graduates=698
[2026-07-13 22:00:28 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-13 22:00:28 UTC]   dashboard_data.json written (1973.4 KB)
[2026-07-13 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-13 22:00:28 UTC] Pipeline complete in 26s
[2026-07-14 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-14 22:00:27 UTC]   Extracted Deals: 4117 records
[2026-07-14 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-14 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-14 22:00:27 UTC]   Extracted Accounts: 2259 records
[2026-07-14 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-14 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-14 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-14 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-14 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-14 22:00:27 UTC]   Transformed ID: applicants=1681 graduates=698
[2026-07-14 22:00:27 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-14 22:00:27 UTC]   dashboard_data.json written (1974.7 KB)
[2026-07-14 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-14 22:00:27 UTC] Pipeline complete in 25s
[2026-07-17 22:00:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-17 22:00:32 UTC]   Extracted Deals: 4122 records
[2026-07-17 22:00:32 UTC]   Extracted Solutions: 122 records
[2026-07-17 22:00:32 UTC]   Extracted Products: 4 records
[2026-07-17 22:00:32 UTC]   Extracted Accounts: 2261 records
[2026-07-17 22:00:32 UTC]   Extracted Forms: 24 records
[2026-07-17 22:00:32 UTC]   Extracted Training_Plans: 167 records
[2026-07-17 22:00:32 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-17 22:00:32 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-17 22:00:32 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-17 22:00:32 UTC]   Transformed ID: applicants=1686 graduates=698
[2026-07-17 22:00:32 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-17 22:00:32 UTC]   dashboard_data.json written (1975.4 KB)
[2026-07-17 22:00:32 UTC]   dashboard_data.json synced to portal/data/
[2026-07-17 22:00:32 UTC] Pipeline complete in 28s
[2026-07-18 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-18 22:00:28 UTC]   Extracted Deals: 4124 records
[2026-07-18 22:00:28 UTC]   Extracted Solutions: 122 records
[2026-07-18 22:00:28 UTC]   Extracted Products: 4 records
[2026-07-18 22:00:28 UTC]   Extracted Accounts: 2261 records
[2026-07-18 22:00:28 UTC]   Extracted Forms: 24 records
[2026-07-18 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-07-18 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-18 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-18 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-18 22:00:28 UTC]   Transformed ID: applicants=1688 graduates=711
[2026-07-18 22:00:28 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-18 22:00:28 UTC]   dashboard_data.json written (1986.8 KB)
[2026-07-18 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-18 22:00:28 UTC] Pipeline complete in 25s
[2026-07-19 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-19 22:00:30 UTC]   Extracted Deals: 4124 records
[2026-07-19 22:00:30 UTC]   Extracted Solutions: 122 records
[2026-07-19 22:00:30 UTC]   Extracted Products: 4 records
[2026-07-19 22:00:30 UTC]   Extracted Accounts: 2261 records
[2026-07-19 22:00:30 UTC]   Extracted Forms: 24 records
[2026-07-19 22:00:30 UTC]   Extracted Training_Plans: 167 records
[2026-07-19 22:00:30 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-19 22:00:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-19 22:00:30 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-19 22:00:30 UTC]   Transformed ID: applicants=1688 graduates=711
[2026-07-19 22:00:30 UTC]   Transformed backbone: applicants=373 graduates=214
[2026-07-19 22:00:30 UTC]   dashboard_data.json written (1986.8 KB)
[2026-07-19 22:00:30 UTC]   dashboard_data.json synced to portal/data/
[2026-07-19 22:00:30 UTC] Pipeline complete in 28s
[2026-07-20 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-20 22:00:28 UTC]   Extracted Deals: 4147 records
[2026-07-20 22:00:28 UTC]   Extracted Solutions: 122 records
[2026-07-20 22:00:28 UTC]   Extracted Products: 4 records
[2026-07-20 22:00:28 UTC]   Extracted Accounts: 2283 records
[2026-07-20 22:00:28 UTC]   Extracted Forms: 24 records
[2026-07-20 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-07-20 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-20 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-20 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-20 22:00:28 UTC]   Transformed ID: applicants=1711 graduates=711
[2026-07-20 22:00:28 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-20 22:00:28 UTC]   dashboard_data.json written (1994.8 KB)
[2026-07-20 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-20 22:00:28 UTC] Pipeline complete in 26s
[2026-07-21 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-21 22:00:27 UTC]   Extracted Deals: 4151 records
[2026-07-21 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-21 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-21 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-07-21 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-21 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-21 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-21 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-21 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-21 22:00:28 UTC]   Transformed ID: applicants=1715 graduates=711
[2026-07-21 22:00:28 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-21 22:00:28 UTC]   dashboard_data.json written (1996.2 KB)
[2026-07-21 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-21 22:00:28 UTC] Pipeline complete in 25s
[2026-07-22 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-22 22:00:27 UTC]   Extracted Deals: 4151 records
[2026-07-22 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-22 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-22 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-07-22 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-22 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-22 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-22 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-22 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-22 22:00:28 UTC]   Transformed ID: applicants=1715 graduates=711
[2026-07-22 22:00:28 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-22 22:00:28 UTC]   dashboard_data.json written (1996.2 KB)
[2026-07-22 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-22 22:00:28 UTC] Pipeline complete in 25s
[2026-07-23 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-23 22:00:33 UTC]   Extracted Deals: 4151 records
[2026-07-23 22:00:33 UTC]   Extracted Solutions: 122 records
[2026-07-23 22:00:33 UTC]   Extracted Products: 4 records
[2026-07-23 22:00:33 UTC]   Extracted Accounts: 2286 records
[2026-07-23 22:00:33 UTC]   Extracted Forms: 24 records
[2026-07-23 22:00:33 UTC]   Extracted Training_Plans: 167 records
[2026-07-23 22:00:33 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-23 22:00:33 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-23 22:00:33 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-23 22:00:33 UTC]   Transformed ID: applicants=1715 graduates=711
[2026-07-23 22:00:33 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-23 22:00:33 UTC]   dashboard_data.json written (1996.2 KB)
[2026-07-23 22:00:33 UTC]   dashboard_data.json synced to portal/data/
[2026-07-23 22:00:33 UTC] Pipeline complete in 31s
[2026-07-26 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-26 22:00:26 UTC]   Extracted Deals: 4153 records
[2026-07-26 22:00:26 UTC]   Extracted Solutions: 122 records
[2026-07-26 22:00:26 UTC]   Extracted Products: 4 records
[2026-07-26 22:00:26 UTC]   Extracted Accounts: 2286 records
[2026-07-26 22:00:26 UTC]   Extracted Forms: 24 records
[2026-07-26 22:00:26 UTC]   Extracted Training_Plans: 167 records
[2026-07-26 22:00:26 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-26 22:00:26 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-26 22:00:26 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-26 22:00:26 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-07-26 22:00:26 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-26 22:00:26 UTC]   dashboard_data.json written (2023.6 KB)
[2026-07-26 22:00:26 UTC]   dashboard_data.json synced to portal/data/
[2026-07-26 22:00:26 UTC] Pipeline complete in 25s
[2026-07-27 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-28 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-28 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-07-28 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-28 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-28 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-07-28 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-28 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-28 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-28 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-28 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-28 22:00:28 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-07-28 22:00:28 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-28 22:00:28 UTC]   dashboard_data.json written (2023.6 KB)
[2026-07-28 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-07-28 22:00:28 UTC] Pipeline complete in 26s
[2026-07-29 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-29 22:00:22 UTC]   [FAIL] Extract failed: HTTPSConnectionPool(host='accounts.zoho.in', port=443): Max retries exceeded with url: /oauth/v2/token?refresh_token=1000.c32dfe71dcaaf591e6b6906053d6c554.e02ee4e0376977177821164392d5ae9d&client_id=1000.W4UPK12SWF551HS4XKSVH83FF76MRK&client_secret=d1e3416bae330241da73c726c2ed67cbb4bfad3c6c&grant_type=refresh_token (Caused by ConnectTimeoutError(<HTTPSConnection(host='accounts.zoho.in', port=443) at 0x1da6ba65940>, 'Connection to accounts.zoho.in timed out. (connect timeout=None)'))
[2026-07-30 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-30 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-07-30 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-07-30 22:00:27 UTC]   Extracted Products: 4 records
[2026-07-30 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-07-30 22:00:27 UTC]   Extracted Forms: 24 records
[2026-07-30 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-07-30 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-30 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-30 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-30 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-07-30 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-30 22:00:27 UTC]   dashboard_data.json written (2023.6 KB)
[2026-07-30 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-30 22:00:27 UTC] Pipeline complete in 25s
[2026-07-31 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-07-31 22:00:26 UTC]   Extracted Deals: 4153 records
[2026-07-31 22:00:26 UTC]   Extracted Solutions: 122 records
[2026-07-31 22:00:26 UTC]   Extracted Products: 4 records
[2026-07-31 22:00:26 UTC]   Extracted Accounts: 2286 records
[2026-07-31 22:00:26 UTC]   Extracted Forms: 24 records
[2026-07-31 22:00:26 UTC]   Extracted Training_Plans: 167 records
[2026-07-31 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-07-31 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-07-31 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-07-31 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-07-31 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-07-31 22:00:27 UTC]   dashboard_data.json written (2023.6 KB)
[2026-07-31 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-07-31 22:00:27 UTC] Pipeline complete in 25s
[2026-08-01 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-01 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-01 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-08-01 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-01 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-01 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-01 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-01 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-01 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-01 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-01 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-01 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-01 22:00:27 UTC]   dashboard_data.json written (2023.6 KB)
[2026-08-01 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-01 22:00:27 UTC] Pipeline complete in 25s
[2026-08-02 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-02 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-02 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-08-02 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-02 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-02 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-02 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-02 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-02 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-02 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-02 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-02 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-02 22:00:27 UTC]   dashboard_data.json written (2023.6 KB)
[2026-08-02 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-02 22:00:27 UTC] Pipeline complete in 25s
[2026-08-03 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-03 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-03 22:00:27 UTC]   Extracted Solutions: 122 records
[2026-08-03 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-03 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-03 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-03 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-03 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-03 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-03 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-03 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-03 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-03 22:00:27 UTC]   dashboard_data.json written (2023.6 KB)
[2026-08-03 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-03 22:00:27 UTC] Pipeline complete in 25s
[2026-08-04 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-04 22:00:22 UTC]   [FAIL] Extract failed: HTTPSConnectionPool(host='accounts.zoho.in', port=443): Max retries exceeded with url: /oauth/v2/token?refresh_token=1000.c32dfe71dcaaf591e6b6906053d6c554.e02ee4e0376977177821164392d5ae9d&client_id=1000.W4UPK12SWF551HS4XKSVH83FF76MRK&client_secret=d1e3416bae330241da73c726c2ed67cbb4bfad3c6c&grant_type=refresh_token (Caused by ConnectTimeoutError(<HTTPSConnection(host='accounts.zoho.in', port=443) at 0x1445ea75940>, 'Connection to accounts.zoho.in timed out. (connect timeout=None)'))
[2026-08-05 22:00:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-05 22:00:26 UTC]   Extracted Deals: 4153 records
[2026-08-05 22:00:26 UTC]   Extracted Solutions: 124 records
[2026-08-05 22:00:26 UTC]   Extracted Products: 4 records
[2026-08-05 22:00:26 UTC]   Extracted Accounts: 2286 records
[2026-08-05 22:00:26 UTC]   Extracted Forms: 24 records
[2026-08-05 22:00:26 UTC]   Extracted Training_Plans: 167 records
[2026-08-05 22:00:26 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-05 22:00:26 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-05 22:00:26 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-05 22:00:26 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-05 22:00:26 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-05 22:00:26 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-05 22:00:26 UTC]   dashboard_data.json synced to portal/data/
[2026-08-05 22:00:26 UTC] Pipeline complete in 25s
[2026-08-06 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-06 22:00:28 UTC]   Extracted Deals: 4153 records
[2026-08-06 22:00:28 UTC]   Extracted Solutions: 124 records
[2026-08-06 22:00:28 UTC]   Extracted Products: 4 records
[2026-08-06 22:00:28 UTC]   Extracted Accounts: 2286 records
[2026-08-06 22:00:28 UTC]   Extracted Forms: 24 records
[2026-08-06 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-08-06 22:00:28 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-06 22:00:28 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-06 22:00:28 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-06 22:00:28 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-06 22:00:28 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-06 22:00:28 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-06 22:00:28 UTC]   dashboard_data.json synced to portal/data/
[2026-08-06 22:00:28 UTC] Pipeline complete in 26s
[2026-08-07 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-07 22:00:28 UTC]   Extracted Deals: 4153 records
[2026-08-07 22:00:28 UTC]   Extracted Solutions: 124 records
[2026-08-07 22:00:28 UTC]   Extracted Products: 4 records
[2026-08-07 22:00:28 UTC]   Extracted Accounts: 2286 records
[2026-08-07 22:00:28 UTC]   Extracted Forms: 24 records
[2026-08-07 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-08-07 22:00:29 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-07 22:00:29 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-07 22:00:29 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-07 22:00:29 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-07 22:00:29 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-07 22:00:29 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-07 22:00:29 UTC]   dashboard_data.json synced to portal/data/
[2026-08-07 22:00:29 UTC] Pipeline complete in 27s
[2026-08-08 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-08 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-08 22:00:27 UTC]   Extracted Solutions: 124 records
[2026-08-08 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-08 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-08 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-08 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-08 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-08 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-08 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-08 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-08 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-08 22:00:27 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-08 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-08 22:00:27 UTC] Pipeline complete in 24s
[2026-08-09 21:30:00 UTC] Repo sync: committed Session 2 feedback form/report (mirrors Session 1), daily-deploy GitHub Actions workflow, Catalyst migration scaffolding (catalyst.json, .catalystrc, portal/.catalyst/), docs (user guide, presentation, screenshots), doc/screenshot generation tooling. Stopped tracking node_modules/ (added to .gitignore) and portal/workers/.wrangler cache (contained account config, matches existing .wrangler/ ignore rule). Merged origin/main, which had diverged with two commits from another device: a 2026-07-10 corrupted-clone recovery commit (GELP forms/tooling, reviewed — no CRM write calls) and a 2026-08-04 Bitwarden Secrets Manager sync commit (tools/pull_secrets_from_bitwarden.ps1, push_secrets_to_bitwarden.ps1 — no hardcoded secrets). Resolved conflicts in deploy_portal.log and progress.md by keeping local (superset) versions. Pushed to origin/main (f79cc3d).
[2026-08-09 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-09 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-09 22:00:27 UTC]   Extracted Solutions: 124 records
[2026-08-09 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-09 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-09 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-09 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-09 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-09 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-09 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-09 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-09 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-09 22:00:27 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-09 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-09 22:00:27 UTC] Pipeline complete in 25s
[2026-08-10 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-10 22:00:32 UTC]   Extracted Deals: 4153 records
[2026-08-10 22:00:32 UTC]   Extracted Solutions: 124 records
[2026-08-10 22:00:32 UTC]   Extracted Products: 4 records
[2026-08-10 22:00:32 UTC]   Extracted Accounts: 2286 records
[2026-08-10 22:00:32 UTC]   Extracted Forms: 24 records
[2026-08-10 22:00:32 UTC]   Extracted Training_Plans: 167 records
[2026-08-10 22:00:32 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-10 22:00:32 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-10 22:00:32 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-10 22:00:32 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-10 22:00:32 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-10 22:00:33 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-10 22:00:33 UTC]   dashboard_data.json synced to portal/data/
[2026-08-10 22:00:33 UTC] Pipeline complete in 30s
[2026-08-11 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-11 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-11 22:00:27 UTC]   Extracted Solutions: 124 records
[2026-08-11 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-11 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-11 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-11 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-11 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-11 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-11 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-11 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-11 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-11 22:00:27 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-11 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-11 22:00:27 UTC] Pipeline complete in 25s
[2026-08-12 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-12 22:00:26 UTC]   Extracted Deals: 4153 records
[2026-08-12 22:00:26 UTC]   Extracted Solutions: 124 records
[2026-08-12 22:00:26 UTC]   Extracted Products: 4 records
[2026-08-12 22:00:26 UTC]   Extracted Accounts: 2286 records
[2026-08-12 22:00:26 UTC]   Extracted Forms: 24 records
[2026-08-12 22:00:26 UTC]   Extracted Training_Plans: 167 records
[2026-08-12 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-12 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-12 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-12 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-12 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-12 22:00:27 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-12 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-12 22:00:27 UTC] Pipeline complete in 25s
[2026-08-13 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-13 22:00:27 UTC]   Extracted Deals: 4153 records
[2026-08-13 22:00:27 UTC]   Extracted Solutions: 124 records
[2026-08-13 22:00:27 UTC]   Extracted Products: 4 records
[2026-08-13 22:00:27 UTC]   Extracted Accounts: 2286 records
[2026-08-13 22:00:27 UTC]   Extracted Forms: 24 records
[2026-08-13 22:00:27 UTC]   Extracted Training_Plans: 167 records
[2026-08-13 22:00:27 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-13 22:00:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-13 22:00:27 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-13 22:00:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-13 22:00:27 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-13 22:00:27 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-13 22:00:27 UTC]   dashboard_data.json synced to portal/data/
[2026-08-13 22:00:27 UTC] Pipeline complete in 25s
[2026-08-14 22:00:02 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-08-14 22:00:28 UTC]   Extracted Deals: 4153 records
[2026-08-14 22:00:28 UTC]   Extracted Solutions: 124 records
[2026-08-14 22:00:28 UTC]   Extracted Products: 4 records
[2026-08-14 22:00:28 UTC]   Extracted Accounts: 2286 records
[2026-08-14 22:00:28 UTC]   Extracted Forms: 24 records
[2026-08-14 22:00:28 UTC]   Extracted Training_Plans: 167 records
[2026-08-14 22:00:29 UTC]   Transformed PH: applicants=748 graduates=586
[2026-08-14 22:00:29 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-08-14 22:00:29 UTC]   Transformed KR: applicants=200 graduates=176
[2026-08-14 22:00:29 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-08-14 22:00:29 UTC]   Transformed backbone: applicants=372 graduates=213
[2026-08-14 22:00:29 UTC]   dashboard_data.json written (2025.7 KB)
[2026-08-14 22:00:29 UTC]   dashboard_data.json synced to portal/data/
[2026-08-14 22:00:29 UTC] Pipeline complete in 26s
[2026-09-02 05:59:22 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-02 06:00:08 UTC]   Extracted Deals: 4227 records
[2026-09-02 06:00:08 UTC]   Extracted Solutions: 125 records
[2026-09-02 06:00:08 UTC]   Extracted Products: 4 records
[2026-09-02 06:00:08 UTC]   Extracted Accounts: 2349 records
[2026-09-02 06:00:08 UTC]   Extracted Forms: 24 records
[2026-09-02 06:00:08 UTC]   Extracted Training_Plans: 167 records
[2026-09-02 06:00:08 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-02 06:00:08 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-02 06:00:08 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-02 06:00:08 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-02 06:00:08 UTC]   Transformed backbone: applicants=446 graduates=213
[2026-09-02 06:00:08 UTC]   dashboard_data.json written (2008.4 KB)
[2026-09-02 06:00:08 UTC]   dashboard_data.json synced to portal/data/
[2026-09-02 06:00:08 UTC] Pipeline complete in 45s
[2026-09-02 06:20:17 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-02 06:21:04 UTC]   Extracted Deals: 4227 records
[2026-09-02 06:21:04 UTC]   Extracted Solutions: 125 records
[2026-09-02 06:21:04 UTC]   Extracted Products: 4 records
[2026-09-02 06:21:04 UTC]   Extracted Accounts: 2349 records
[2026-09-02 06:21:04 UTC]   Extracted Forms: 24 records
[2026-09-02 06:21:04 UTC]   Extracted Training_Plans: 167 records
[2026-09-02 06:21:04 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-02 06:21:04 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-02 06:21:04 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-02 06:21:04 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-02 06:21:04 UTC]   Transformed backbone: applicants=446 graduates=213
[2026-09-02 06:21:04 UTC]   dashboard_data.json written (2008.4 KB)
[2026-09-02 06:21:04 UTC]   dashboard_data.json synced to portal/data/
[2026-09-02 06:21:04 UTC] Pipeline complete in 46s
[2026-09-03 02:39:54 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-03 02:40:36 UTC]   Extracted Deals: 4230 records
[2026-09-03 02:40:36 UTC]   Extracted Solutions: 125 records
[2026-09-03 02:40:36 UTC]   Extracted Products: 4 records
[2026-09-03 02:40:36 UTC]   Extracted Accounts: 2352 records
[2026-09-03 02:40:36 UTC]   Extracted Forms: 24 records
[2026-09-03 02:40:36 UTC]   Extracted Training_Plans: 167 records
[2026-09-03 02:40:37 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-03 02:40:37 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-03 02:40:37 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-03 02:40:37 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-03 02:40:37 UTC]   Transformed backbone: applicants=449 graduates=213
[2026-09-03 02:40:37 UTC]   dashboard_data.json written (2009.4 KB)
[2026-09-03 02:40:37 UTC]   dashboard_data.json synced to portal/data/
[2026-09-03 02:40:37 UTC] Pipeline complete in 42s
[2026-09-04 02:36:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-04 02:37:11 UTC]   Extracted Deals: 4231 records
[2026-09-04 02:37:11 UTC]   Extracted Solutions: 125 records
[2026-09-04 02:37:11 UTC]   Extracted Products: 4 records
[2026-09-04 02:37:11 UTC]   Extracted Accounts: 2352 records
[2026-09-04 02:37:11 UTC]   Extracted Forms: 24 records
[2026-09-04 02:37:11 UTC]   Extracted Training_Plans: 167 records
[2026-09-04 02:37:12 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-04 02:37:12 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-04 02:37:12 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-04 02:37:12 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-04 02:37:12 UTC]   Transformed backbone: applicants=450 graduates=213
[2026-09-04 02:37:12 UTC]   dashboard_data.json written (2009.7 KB)
[2026-09-04 02:37:12 UTC]   dashboard_data.json synced to portal/data/
[2026-09-04 02:37:12 UTC] Pipeline complete in 47s
[2026-09-05 02:37:37 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-05 02:38:20 UTC]   Extracted Deals: 4237 records
[2026-09-05 02:38:20 UTC]   Extracted Solutions: 125 records
[2026-09-05 02:38:20 UTC]   Extracted Products: 4 records
[2026-09-05 02:38:20 UTC]   Extracted Accounts: 2355 records
[2026-09-05 02:38:20 UTC]   Extracted Forms: 24 records
[2026-09-05 02:38:20 UTC]   Extracted Training_Plans: 167 records
[2026-09-05 02:38:20 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-05 02:38:20 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-05 02:38:20 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-05 02:38:20 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-05 02:38:20 UTC]   Transformed backbone: applicants=456 graduates=213
[2026-09-05 02:38:20 UTC]   dashboard_data.json written (2011.5 KB)
[2026-09-05 02:38:20 UTC]   dashboard_data.json synced to portal/data/
[2026-09-05 02:38:20 UTC] Pipeline complete in 43s
[2026-09-06 02:34:36 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-06 02:35:18 UTC]   Extracted Deals: 4238 records
[2026-09-06 02:35:18 UTC]   Extracted Solutions: 125 records
[2026-09-06 02:35:18 UTC]   Extracted Products: 4 records
[2026-09-06 02:35:18 UTC]   Extracted Accounts: 2356 records
[2026-09-06 02:35:18 UTC]   Extracted Forms: 24 records
[2026-09-06 02:35:18 UTC]   Extracted Training_Plans: 167 records
[2026-09-06 02:35:18 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-06 02:35:18 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-06 02:35:18 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-06 02:35:18 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-06 02:35:18 UTC]   Transformed backbone: applicants=457 graduates=213
[2026-09-06 02:35:18 UTC]   dashboard_data.json written (2011.8 KB)
[2026-09-06 02:35:18 UTC]   dashboard_data.json synced to portal/data/
[2026-09-06 02:35:18 UTC] Pipeline complete in 42s
[2026-09-07 02:32:26 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-07 02:33:08 UTC]   Extracted Deals: 4238 records
[2026-09-07 02:33:08 UTC]   Extracted Solutions: 126 records
[2026-09-07 02:33:08 UTC]   Extracted Products: 4 records
[2026-09-07 02:33:08 UTC]   Extracted Accounts: 2356 records
[2026-09-07 02:33:08 UTC]   Extracted Forms: 24 records
[2026-09-07 02:33:08 UTC]   Extracted Training_Plans: 167 records
[2026-09-07 02:33:08 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-07 02:33:08 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-07 02:33:08 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-07 02:33:08 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-07 02:33:08 UTC]   Transformed backbone: applicants=457 graduates=213
[2026-09-07 02:33:08 UTC]   dashboard_data.json written (2012.8 KB)
[2026-09-07 02:33:08 UTC]   dashboard_data.json synced to portal/data/
[2026-09-07 02:33:08 UTC] Pipeline complete in 42s
[2026-09-08 02:45:30 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-08 02:46:14 UTC]   Extracted Deals: 4238 records
[2026-09-08 02:46:14 UTC]   Extracted Solutions: 126 records
[2026-09-08 02:46:14 UTC]   Extracted Products: 4 records
[2026-09-08 02:46:14 UTC]   Extracted Accounts: 2356 records
[2026-09-08 02:46:14 UTC]   Extracted Forms: 24 records
[2026-09-08 02:46:14 UTC]   Extracted Training_Plans: 167 records
[2026-09-08 02:46:15 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-08 02:46:15 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-08 02:46:15 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-08 02:46:15 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-08 02:46:15 UTC]   Transformed backbone: applicants=457 graduates=213
[2026-09-08 02:46:15 UTC]   dashboard_data.json written (2012.8 KB)
[2026-09-08 02:46:15 UTC]   dashboard_data.json synced to portal/data/
[2026-09-08 02:46:15 UTC] Pipeline complete in 44s
[2026-09-09 02:45:20 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-09 02:46:08 UTC]   Extracted Deals: 4239 records
[2026-09-09 02:46:08 UTC]   Extracted Solutions: 126 records
[2026-09-09 02:46:08 UTC]   Extracted Products: 4 records
[2026-09-09 02:46:08 UTC]   Extracted Accounts: 2356 records
[2026-09-09 02:46:08 UTC]   Extracted Forms: 24 records
[2026-09-09 02:46:08 UTC]   Extracted Training_Plans: 167 records
[2026-09-09 02:46:08 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-09 02:46:08 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-09 02:46:08 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-09 02:46:08 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-09 02:46:08 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-09 02:46:08 UTC]   dashboard_data.json written (2013.1 KB)
[2026-09-09 02:46:08 UTC]   dashboard_data.json synced to portal/data/
[2026-09-09 02:46:08 UTC] Pipeline complete in 48s
[2026-09-10 02:47:08 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-10 02:47:51 UTC]   Extracted Deals: 4239 records
[2026-09-10 02:47:51 UTC]   Extracted Solutions: 126 records
[2026-09-10 02:47:51 UTC]   Extracted Products: 4 records
[2026-09-10 02:47:51 UTC]   Extracted Accounts: 2356 records
[2026-09-10 02:47:51 UTC]   Extracted Forms: 24 records
[2026-09-10 02:47:51 UTC]   Extracted Training_Plans: 167 records
[2026-09-10 02:47:51 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-10 02:47:51 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-10 02:47:51 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-10 02:47:51 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-10 02:47:51 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-10 02:47:51 UTC]   dashboard_data.json written (2013.1 KB)
[2026-09-10 02:47:51 UTC]   dashboard_data.json synced to portal/data/
[2026-09-10 02:47:51 UTC] Pipeline complete in 42s
[2026-09-11 02:40:10 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-11 02:40:54 UTC]   Extracted Deals: 4239 records
[2026-09-11 02:40:54 UTC]   Extracted Solutions: 126 records
[2026-09-11 02:40:54 UTC]   Extracted Products: 4 records
[2026-09-11 02:40:54 UTC]   Extracted Accounts: 2356 records
[2026-09-11 02:40:54 UTC]   Extracted Forms: 24 records
[2026-09-11 02:40:54 UTC]   Extracted Training_Plans: 167 records
[2026-09-11 02:40:54 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-11 02:40:54 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-11 02:40:54 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-11 02:40:54 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-11 02:40:54 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-11 02:40:54 UTC]   dashboard_data.json written (2013.1 KB)
[2026-09-11 02:40:54 UTC]   dashboard_data.json synced to portal/data/
[2026-09-11 02:40:54 UTC] Pipeline complete in 43s
[2026-09-12 02:49:52 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-12 02:50:34 UTC]   Extracted Deals: 4239 records
[2026-09-12 02:50:34 UTC]   Extracted Solutions: 127 records
[2026-09-12 02:50:34 UTC]   Extracted Products: 4 records
[2026-09-12 02:50:34 UTC]   Extracted Accounts: 2356 records
[2026-09-12 02:50:34 UTC]   Extracted Forms: 24 records
[2026-09-12 02:50:34 UTC]   Extracted Training_Plans: 167 records
[2026-09-12 02:50:35 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-12 02:50:35 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-12 02:50:35 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-12 02:50:35 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-12 02:50:35 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-12 02:50:35 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-12 02:50:35 UTC]   dashboard_data.json synced to portal/data/
[2026-09-12 02:50:35 UTC] Pipeline complete in 42s
[2026-09-13 02:48:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-13 02:49:01 UTC]   Extracted Deals: 4239 records
[2026-09-13 02:49:01 UTC]   Extracted Solutions: 127 records
[2026-09-13 02:49:01 UTC]   Extracted Products: 4 records
[2026-09-13 02:49:01 UTC]   Extracted Accounts: 2356 records
[2026-09-13 02:49:01 UTC]   Extracted Forms: 24 records
[2026-09-13 02:49:01 UTC]   Extracted Training_Plans: 167 records
[2026-09-13 02:49:02 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-13 02:49:02 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-13 02:49:02 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-13 02:49:02 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-13 02:49:02 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-13 02:49:02 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-13 02:49:02 UTC]   dashboard_data.json synced to portal/data/
[2026-09-13 02:49:02 UTC] Pipeline complete in 37s
[2026-09-14 03:02:31 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-14 03:03:14 UTC]   Extracted Deals: 4239 records
[2026-09-14 03:03:14 UTC]   Extracted Solutions: 127 records
[2026-09-14 03:03:14 UTC]   Extracted Products: 4 records
[2026-09-14 03:03:14 UTC]   Extracted Accounts: 2356 records
[2026-09-14 03:03:14 UTC]   Extracted Forms: 24 records
[2026-09-14 03:03:14 UTC]   Extracted Training_Plans: 167 records
[2026-09-14 03:03:14 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-14 03:03:14 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-14 03:03:14 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-14 03:03:14 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-14 03:03:14 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-14 03:03:14 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-14 03:03:14 UTC]   dashboard_data.json synced to portal/data/
[2026-09-14 03:03:14 UTC] Pipeline complete in 42s
[2026-09-15 03:04:48 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-15 03:05:33 UTC]   Extracted Deals: 4239 records
[2026-09-15 03:05:33 UTC]   Extracted Solutions: 127 records
[2026-09-15 03:05:33 UTC]   Extracted Products: 4 records
[2026-09-15 03:05:33 UTC]   Extracted Accounts: 2356 records
[2026-09-15 03:05:33 UTC]   Extracted Forms: 24 records
[2026-09-15 03:05:33 UTC]   Extracted Training_Plans: 167 records
[2026-09-15 03:05:33 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-15 03:05:33 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-15 03:05:33 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-15 03:05:33 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-15 03:05:33 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-15 03:05:33 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-15 03:05:33 UTC]   dashboard_data.json synced to portal/data/
[2026-09-15 03:05:33 UTC] Pipeline complete in 44s
[2026-09-16 03:01:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-16 03:01:51 UTC]   Extracted Deals: 4239 records
[2026-09-16 03:01:51 UTC]   Extracted Solutions: 127 records
[2026-09-16 03:01:51 UTC]   Extracted Products: 4 records
[2026-09-16 03:01:51 UTC]   Extracted Accounts: 2356 records
[2026-09-16 03:01:51 UTC]   Extracted Forms: 24 records
[2026-09-16 03:01:51 UTC]   Extracted Training_Plans: 167 records
[2026-09-16 03:01:51 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-16 03:01:51 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-16 03:01:51 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-16 03:01:51 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-16 03:01:51 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-16 03:01:51 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-16 03:01:51 UTC]   dashboard_data.json synced to portal/data/
[2026-09-16 03:01:51 UTC] Pipeline complete in 42s
[2026-09-17 03:04:34 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-17 03:05:11 UTC]   Extracted Deals: 4239 records
[2026-09-17 03:05:11 UTC]   Extracted Solutions: 127 records
[2026-09-17 03:05:11 UTC]   Extracted Products: 4 records
[2026-09-17 03:05:11 UTC]   Extracted Accounts: 2356 records
[2026-09-17 03:05:11 UTC]   Extracted Forms: 24 records
[2026-09-17 03:05:11 UTC]   Extracted Training_Plans: 167 records
[2026-09-17 03:05:11 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-17 03:05:11 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-17 03:05:11 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-17 03:05:11 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-17 03:05:11 UTC]   Transformed backbone: applicants=458 graduates=213
[2026-09-17 03:05:11 UTC]   dashboard_data.json written (2013.7 KB)
[2026-09-17 03:05:11 UTC]   dashboard_data.json synced to portal/data/
[2026-09-17 03:05:11 UTC] Pipeline complete in 37s
[2026-09-18 02:52:26 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-18 02:53:05 UTC]   Extracted Deals: 4240 records
[2026-09-18 02:53:05 UTC]   Extracted Solutions: 127 records
[2026-09-18 02:53:05 UTC]   Extracted Products: 4 records
[2026-09-18 02:53:05 UTC]   Extracted Accounts: 2357 records
[2026-09-18 02:53:05 UTC]   Extracted Forms: 24 records
[2026-09-18 02:53:05 UTC]   Extracted Training_Plans: 167 records
[2026-09-18 02:53:05 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-18 02:53:05 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-18 02:53:05 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-18 02:53:05 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-18 02:53:05 UTC]   Transformed backbone: applicants=459 graduates=213
[2026-09-18 02:53:05 UTC]   dashboard_data.json written (2014.2 KB)
[2026-09-18 02:53:05 UTC]   dashboard_data.json synced to portal/data/
[2026-09-18 02:53:05 UTC] Pipeline complete in 38s
[2026-09-19 02:50:31 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-19 02:51:12 UTC]   Extracted Deals: 4240 records
[2026-09-19 02:51:12 UTC]   Extracted Solutions: 127 records
[2026-09-19 02:51:12 UTC]   Extracted Products: 4 records
[2026-09-19 02:51:12 UTC]   Extracted Accounts: 2357 records
[2026-09-19 02:51:12 UTC]   Extracted Forms: 24 records
[2026-09-19 02:51:12 UTC]   Extracted Training_Plans: 167 records
[2026-09-19 02:51:12 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-19 02:51:12 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-19 02:51:12 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-19 02:51:12 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-19 02:51:12 UTC]   Transformed backbone: applicants=459 graduates=213
[2026-09-19 02:51:13 UTC]   dashboard_data.json written (2014.2 KB)
[2026-09-19 02:51:13 UTC]   dashboard_data.json synced to portal/data/
[2026-09-19 02:51:13 UTC] Pipeline complete in 41s
[2026-09-20 03:02:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-20 03:03:34 UTC]   Extracted Deals: 4240 records
[2026-09-20 03:03:34 UTC]   Extracted Solutions: 127 records
[2026-09-20 03:03:34 UTC]   Extracted Products: 4 records
[2026-09-20 03:03:34 UTC]   Extracted Accounts: 2357 records
[2026-09-20 03:03:34 UTC]   Extracted Forms: 24 records
[2026-09-20 03:03:34 UTC]   Extracted Training_Plans: 167 records
[2026-09-20 03:03:34 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-20 03:03:34 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-20 03:03:34 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-20 03:03:34 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-20 03:03:34 UTC]   Transformed backbone: applicants=459 graduates=213
[2026-09-20 03:03:34 UTC]   dashboard_data.json written (2014.2 KB)
[2026-09-20 03:03:34 UTC]   dashboard_data.json synced to portal/data/
[2026-09-20 03:03:34 UTC] Pipeline complete in 42s
[2026-09-21 03:00:26 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-21 03:01:06 UTC]   Extracted Deals: 4240 records
[2026-09-21 03:01:06 UTC]   Extracted Solutions: 127 records
[2026-09-21 03:01:06 UTC]   Extracted Products: 4 records
[2026-09-21 03:01:06 UTC]   Extracted Accounts: 2357 records
[2026-09-21 03:01:06 UTC]   Extracted Forms: 24 records
[2026-09-21 03:01:06 UTC]   Extracted Training_Plans: 167 records
[2026-09-21 03:01:06 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-21 03:01:06 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-21 03:01:06 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-21 03:01:06 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-21 03:01:06 UTC]   Transformed backbone: applicants=459 graduates=213
[2026-09-21 03:01:06 UTC]   dashboard_data.json written (2014.2 KB)
[2026-09-21 03:01:06 UTC]   dashboard_data.json synced to portal/data/
[2026-09-21 03:01:06 UTC] Pipeline complete in 40s
[2026-09-22 02:59:36 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-22 03:00:11 UTC]   Extracted Deals: 4241 records
[2026-09-22 03:00:11 UTC]   Extracted Solutions: 127 records
[2026-09-22 03:00:11 UTC]   Extracted Products: 4 records
[2026-09-22 03:00:11 UTC]   Extracted Accounts: 2358 records
[2026-09-22 03:00:11 UTC]   Extracted Forms: 24 records
[2026-09-22 03:00:11 UTC]   Extracted Training_Plans: 167 records
[2026-09-22 03:00:11 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-22 03:00:11 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-22 03:00:11 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-22 03:00:11 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-22 03:00:11 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-22 03:00:11 UTC]   dashboard_data.json written (2014.4 KB)
[2026-09-22 03:00:11 UTC]   dashboard_data.json synced to portal/data/
[2026-09-22 03:00:11 UTC] Pipeline complete in 35s
[2026-09-23 02:59:42 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-23 03:00:21 UTC]   Extracted Deals: 4241 records
[2026-09-23 03:00:21 UTC]   Extracted Solutions: 127 records
[2026-09-23 03:00:21 UTC]   Extracted Products: 4 records
[2026-09-23 03:00:21 UTC]   Extracted Accounts: 2358 records
[2026-09-23 03:00:21 UTC]   Extracted Forms: 24 records
[2026-09-23 03:00:21 UTC]   Extracted Training_Plans: 167 records
[2026-09-23 03:00:21 UTC]   Transformed PH: applicants=748 graduates=586
[2026-09-23 03:00:21 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-23 03:00:21 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-23 03:00:21 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-23 03:00:21 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-23 03:00:21 UTC]   dashboard_data.json written (2014.4 KB)
[2026-09-23 03:00:21 UTC]   dashboard_data.json synced to portal/data/
[2026-09-23 03:00:21 UTC] Pipeline complete in 39s
[2026-09-24 02:50:53 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-24 02:51:37 UTC]   Extracted Deals: 4244 records
[2026-09-24 02:51:37 UTC]   Extracted Solutions: 127 records
[2026-09-24 02:51:37 UTC]   Extracted Products: 4 records
[2026-09-24 02:51:37 UTC]   Extracted Accounts: 2361 records
[2026-09-24 02:51:37 UTC]   Extracted Forms: 24 records
[2026-09-24 02:51:37 UTC]   Extracted Training_Plans: 167 records
[2026-09-24 02:51:37 UTC]   Transformed PH: applicants=751 graduates=586
[2026-09-24 02:51:37 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-24 02:51:37 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-24 02:51:37 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-24 02:51:37 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-24 02:51:37 UTC]   dashboard_data.json written (2016.2 KB)
[2026-09-24 02:51:37 UTC]   dashboard_data.json synced to portal/data/
[2026-09-24 02:51:37 UTC] Pipeline complete in 43s
[2026-09-25 03:07:19 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-25 03:08:03 UTC]   Extracted Deals: 4244 records
[2026-09-25 03:08:03 UTC]   Extracted Solutions: 127 records
[2026-09-25 03:08:03 UTC]   Extracted Products: 4 records
[2026-09-25 03:08:03 UTC]   Extracted Accounts: 2361 records
[2026-09-25 03:08:03 UTC]   Extracted Forms: 24 records
[2026-09-25 03:08:03 UTC]   Extracted Training_Plans: 167 records
[2026-09-25 03:08:03 UTC]   Transformed PH: applicants=751 graduates=586
[2026-09-25 03:08:03 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-25 03:08:03 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-25 03:08:03 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-25 03:08:03 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-25 03:08:03 UTC]   dashboard_data.json written (2016.2 KB)
[2026-09-25 03:08:03 UTC]   dashboard_data.json synced to portal/data/
[2026-09-25 03:08:03 UTC] Pipeline complete in 44s
[2026-09-26 03:11:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-26 03:11:43 UTC]   Extracted Deals: 4248 records
[2026-09-26 03:11:43 UTC]   Extracted Solutions: 127 records
[2026-09-26 03:11:43 UTC]   Extracted Products: 4 records
[2026-09-26 03:11:43 UTC]   Extracted Accounts: 2364 records
[2026-09-26 03:11:43 UTC]   Extracted Forms: 24 records
[2026-09-26 03:11:43 UTC]   Extracted Training_Plans: 167 records
[2026-09-26 03:11:43 UTC]   Transformed PH: applicants=755 graduates=586
[2026-09-26 03:11:43 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-26 03:11:43 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-26 03:11:43 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-26 03:11:43 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-26 03:11:43 UTC]   dashboard_data.json written (2017.3 KB)
[2026-09-26 03:11:43 UTC]   dashboard_data.json synced to portal/data/
[2026-09-26 03:11:43 UTC] Pipeline complete in 41s
[2026-09-27 03:18:16 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-27 03:18:58 UTC]   Extracted Deals: 4260 records
[2026-09-27 03:18:58 UTC]   Extracted Solutions: 127 records
[2026-09-27 03:18:58 UTC]   Extracted Products: 4 records
[2026-09-27 03:18:58 UTC]   Extracted Accounts: 2368 records
[2026-09-27 03:18:58 UTC]   Extracted Forms: 24 records
[2026-09-27 03:18:58 UTC]   Extracted Training_Plans: 167 records
[2026-09-27 03:18:59 UTC]   Transformed PH: applicants=767 graduates=586
[2026-09-27 03:18:59 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-27 03:18:59 UTC]   Transformed KR: applicants=200 graduates=176
[2026-09-27 03:18:59 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-27 03:18:59 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-27 03:18:59 UTC]   dashboard_data.json written (2019.1 KB)
[2026-09-27 03:18:59 UTC]   dashboard_data.json synced to portal/data/
[2026-09-27 03:18:59 UTC] Pipeline complete in 42s
[2026-09-28 03:15:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-28 03:16:06 UTC]   Extracted Deals: 4261 records
[2026-09-28 03:16:06 UTC]   Extracted Solutions: 127 records
[2026-09-28 03:16:06 UTC]   Extracted Products: 4 records
[2026-09-28 03:16:06 UTC]   Extracted Accounts: 2369 records
[2026-09-28 03:16:06 UTC]   Extracted Forms: 24 records
[2026-09-28 03:16:06 UTC]   Extracted Training_Plans: 167 records
[2026-09-28 03:16:06 UTC]   Transformed PH: applicants=767 graduates=586
[2026-09-28 03:16:06 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-28 03:16:06 UTC]   Transformed KR: applicants=201 graduates=176
[2026-09-28 03:16:06 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-28 03:16:06 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-28 03:16:06 UTC]   dashboard_data.json written (2020.1 KB)
[2026-09-28 03:16:06 UTC]   dashboard_data.json synced to portal/data/
[2026-09-28 03:16:06 UTC] Pipeline complete in 42s
[2026-09-29 03:53:11 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-29 03:53:55 UTC]   Extracted Deals: 4263 records
[2026-09-29 03:53:55 UTC]   Extracted Solutions: 127 records
[2026-09-29 03:53:55 UTC]   Extracted Products: 4 records
[2026-09-29 03:53:55 UTC]   Extracted Accounts: 2371 records
[2026-09-29 03:53:55 UTC]   Extracted Forms: 24 records
[2026-09-29 03:53:55 UTC]   Extracted Training_Plans: 167 records
[2026-09-29 03:53:55 UTC]   Transformed PH: applicants=769 graduates=586
[2026-09-29 03:53:55 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-29 03:53:55 UTC]   Transformed KR: applicants=201 graduates=176
[2026-09-29 03:53:55 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-29 03:53:55 UTC]   Transformed backbone: applicants=460 graduates=213
[2026-09-29 03:53:55 UTC]   dashboard_data.json written (2020.9 KB)
[2026-09-29 03:53:55 UTC]   dashboard_data.json synced to portal/data/
[2026-09-29 03:53:55 UTC] Pipeline complete in 44s
[2026-09-30 03:41:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-09-30 03:41:53 UTC]   Extracted Deals: 4263 records
[2026-09-30 03:41:53 UTC]   Extracted Solutions: 127 records
[2026-09-30 03:41:53 UTC]   Extracted Products: 4 records
[2026-09-30 03:41:53 UTC]   Extracted Accounts: 2371 records
[2026-09-30 03:41:53 UTC]   Extracted Forms: 24 records
[2026-09-30 03:41:53 UTC]   Extracted Training_Plans: 167 records
[2026-09-30 03:41:53 UTC]   Transformed PH: applicants=769 graduates=586
[2026-09-30 03:41:53 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-09-30 03:41:53 UTC]   Transformed KR: applicants=201 graduates=176
[2026-09-30 03:41:53 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-09-30 03:41:53 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-09-30 03:41:53 UTC]   dashboard_data.json written (2020.9 KB)
[2026-09-30 03:41:53 UTC]   dashboard_data.json synced to portal/data/
[2026-09-30 03:41:53 UTC] Pipeline complete in 44s
[2026-10-01 03:47:07 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-01 03:47:51 UTC]   Extracted Deals: 4265 records
[2026-10-01 03:47:51 UTC]   Extracted Solutions: 127 records
[2026-10-01 03:47:51 UTC]   Extracted Products: 4 records
[2026-10-01 03:47:51 UTC]   Extracted Accounts: 2373 records
[2026-10-01 03:47:51 UTC]   Extracted Forms: 24 records
[2026-10-01 03:47:51 UTC]   Extracted Training_Plans: 167 records
[2026-10-01 03:47:51 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-01 03:47:51 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-01 03:47:51 UTC]   Transformed KR: applicants=203 graduates=176
[2026-10-01 03:47:51 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-01 03:47:51 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-10-01 03:47:51 UTC]   dashboard_data.json written (2021.8 KB)
[2026-10-01 03:47:51 UTC]   dashboard_data.json synced to portal/data/
[2026-10-01 03:47:51 UTC] Pipeline complete in 44s
[2026-10-02 03:45:39 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-02 03:46:23 UTC]   Extracted Deals: 4265 records
[2026-10-02 03:46:23 UTC]   Extracted Solutions: 127 records
[2026-10-02 03:46:23 UTC]   Extracted Products: 4 records
[2026-10-02 03:46:23 UTC]   Extracted Accounts: 2373 records
[2026-10-02 03:46:23 UTC]   Extracted Forms: 24 records
[2026-10-02 03:46:23 UTC]   Extracted Training_Plans: 167 records
[2026-10-02 03:46:23 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-02 03:46:23 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-02 03:46:23 UTC]   Transformed KR: applicants=203 graduates=176
[2026-10-02 03:46:23 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-02 03:46:23 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-10-02 03:46:23 UTC]   dashboard_data.json written (2021.9 KB)
[2026-10-02 03:46:23 UTC]   dashboard_data.json synced to portal/data/
[2026-10-02 03:46:23 UTC] Pipeline complete in 43s
[2026-10-03 03:30:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-03 03:30:44 UTC]   Extracted Deals: 4265 records
[2026-10-03 03:30:44 UTC]   Extracted Solutions: 127 records
[2026-10-03 03:30:44 UTC]   Extracted Products: 4 records
[2026-10-03 03:30:44 UTC]   Extracted Accounts: 2373 records
[2026-10-03 03:30:44 UTC]   Extracted Forms: 24 records
[2026-10-03 03:30:44 UTC]   Extracted Training_Plans: 167 records
[2026-10-03 03:30:44 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-03 03:30:44 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-03 03:30:44 UTC]   Transformed KR: applicants=203 graduates=176
[2026-10-03 03:30:44 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-03 03:30:44 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-10-03 03:30:44 UTC]   dashboard_data.json written (2021.9 KB)
[2026-10-03 03:30:44 UTC]   dashboard_data.json synced to portal/data/
[2026-10-03 03:30:44 UTC] Pipeline complete in 41s
[2026-10-04 03:58:21 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-04 03:59:02 UTC]   Extracted Deals: 4265 records
[2026-10-04 03:59:02 UTC]   Extracted Solutions: 127 records
[2026-10-04 03:59:02 UTC]   Extracted Products: 4 records
[2026-10-04 03:59:02 UTC]   Extracted Accounts: 2373 records
[2026-10-04 03:59:02 UTC]   Extracted Forms: 24 records
[2026-10-04 03:59:02 UTC]   Extracted Training_Plans: 167 records
[2026-10-04 03:59:02 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-04 03:59:02 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-04 03:59:02 UTC]   Transformed KR: applicants=203 graduates=176
[2026-10-04 03:59:02 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-04 03:59:02 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-10-04 03:59:02 UTC]   dashboard_data.json written (2021.9 KB)
[2026-10-04 03:59:02 UTC]   dashboard_data.json synced to portal/data/
[2026-10-04 03:59:02 UTC] Pipeline complete in 40s
[2026-10-05 03:43:21 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-05 03:44:01 UTC]   Extracted Deals: 4265 records
[2026-10-05 03:44:01 UTC]   Extracted Solutions: 127 records
[2026-10-05 03:44:01 UTC]   Extracted Products: 4 records
[2026-10-05 03:44:01 UTC]   Extracted Accounts: 2373 records
[2026-10-05 03:44:01 UTC]   Extracted Forms: 24 records
[2026-10-05 03:44:01 UTC]   Extracted Training_Plans: 167 records
[2026-10-05 03:44:01 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-05 03:44:01 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-05 03:44:01 UTC]   Transformed KR: applicants=203 graduates=176
[2026-10-05 03:44:01 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-05 03:44:01 UTC]   Transformed backbone: applicants=460 graduates=240
[2026-10-05 03:44:01 UTC]   dashboard_data.json written (2021.6 KB)
[2026-10-05 03:44:01 UTC]   dashboard_data.json synced to portal/data/
[2026-10-05 03:44:01 UTC] Pipeline complete in 40s
[2026-10-06 04:31:23 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-06 04:32:14 UTC]   Extracted Deals: 4418 records
[2026-10-06 04:32:14 UTC]   Extracted Solutions: 128 records
[2026-10-06 04:32:14 UTC]   Extracted Products: 4 records
[2026-10-06 04:32:14 UTC]   Extracted Accounts: 2373 records
[2026-10-06 04:32:14 UTC]   Extracted Forms: 24 records
[2026-10-06 04:32:14 UTC]   Extracted Training_Plans: 167 records
[2026-10-06 04:32:14 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-06 04:32:14 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-06 04:32:14 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-06 04:32:14 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-06 04:32:14 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-06 04:32:14 UTC]   dashboard_data.json written (2023.7 KB)
[2026-10-06 04:32:14 UTC]   dashboard_data.json synced to portal/data/
[2026-10-06 04:32:14 UTC] Pipeline complete in 51s
[2026-10-07 03:57:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-07 03:57:57 UTC]   Extracted Deals: 4418 records
[2026-10-07 03:57:57 UTC]   Extracted Solutions: 128 records
[2026-10-07 03:57:57 UTC]   Extracted Products: 4 records
[2026-10-07 03:57:57 UTC]   Extracted Accounts: 2373 records
[2026-10-07 03:57:57 UTC]   Extracted Forms: 24 records
[2026-10-07 03:57:57 UTC]   Extracted Training_Plans: 167 records
[2026-10-07 03:57:57 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-07 03:57:57 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-07 03:57:57 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-07 03:57:57 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-07 03:57:57 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-07 03:57:57 UTC]   dashboard_data.json written (2024.0 KB)
[2026-10-07 03:57:57 UTC]   dashboard_data.json synced to portal/data/
[2026-10-07 03:57:57 UTC] Pipeline complete in 47s
[2026-10-08 04:10:19 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-08 04:11:05 UTC]   Extracted Deals: 4418 records
[2026-10-08 04:11:05 UTC]   Extracted Solutions: 128 records
[2026-10-08 04:11:05 UTC]   Extracted Products: 4 records
[2026-10-08 04:11:05 UTC]   Extracted Accounts: 2373 records
[2026-10-08 04:11:05 UTC]   Extracted Forms: 24 records
[2026-10-08 04:11:05 UTC]   Extracted Training_Plans: 167 records
[2026-10-08 04:11:05 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-08 04:11:05 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-08 04:11:05 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-08 04:11:05 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-08 04:11:05 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-08 04:11:05 UTC]   dashboard_data.json written (2024.0 KB)
[2026-10-08 04:11:05 UTC]   dashboard_data.json synced to portal/data/
[2026-10-08 04:11:05 UTC] Pipeline complete in 46s
[2026-10-09 04:15:58 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-09 04:16:45 UTC]   Extracted Deals: 4418 records
[2026-10-09 04:16:45 UTC]   Extracted Solutions: 128 records
[2026-10-09 04:16:45 UTC]   Extracted Products: 4 records
[2026-10-09 04:16:45 UTC]   Extracted Accounts: 2373 records
[2026-10-09 04:16:45 UTC]   Extracted Forms: 24 records
[2026-10-09 04:16:45 UTC]   Extracted Training_Plans: 167 records
[2026-10-09 04:16:45 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-09 04:16:45 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-09 04:16:45 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-09 04:16:45 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-09 04:16:45 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-09 04:16:45 UTC]   dashboard_data.json written (2023.7 KB)
[2026-10-09 04:16:45 UTC]   dashboard_data.json synced to portal/data/
[2026-10-09 04:16:45 UTC] Pipeline complete in 47s
[2026-10-10 04:00:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-10 04:01:32 UTC]   Extracted Deals: 4418 records
[2026-10-10 04:01:32 UTC]   Extracted Solutions: 128 records
[2026-10-10 04:01:32 UTC]   Extracted Products: 4 records
[2026-10-10 04:01:32 UTC]   Extracted Accounts: 2373 records
[2026-10-10 04:01:32 UTC]   Extracted Forms: 24 records
[2026-10-10 04:01:32 UTC]   Extracted Training_Plans: 167 records
[2026-10-10 04:01:32 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-10 04:01:32 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-10 04:01:32 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-10 04:01:32 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-10 04:01:32 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-10 04:01:33 UTC]   dashboard_data.json written (2023.7 KB)
[2026-10-10 04:01:33 UTC]   dashboard_data.json synced to portal/data/
[2026-10-10 04:01:33 UTC] Pipeline complete in 41s
[2026-10-11 03:35:49 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-11 03:36:27 UTC]   Extracted Deals: 4418 records
[2026-10-11 03:36:27 UTC]   Extracted Solutions: 128 records
[2026-10-11 03:36:27 UTC]   Extracted Products: 4 records
[2026-10-11 03:36:27 UTC]   Extracted Accounts: 2373 records
[2026-10-11 03:36:27 UTC]   Extracted Forms: 24 records
[2026-10-11 03:36:27 UTC]   Extracted Training_Plans: 167 records
[2026-10-11 03:36:27 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-11 03:36:27 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-11 03:36:27 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-11 03:36:27 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-11 03:36:27 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-11 03:36:27 UTC]   dashboard_data.json written (2023.7 KB)
[2026-10-11 03:36:27 UTC]   dashboard_data.json synced to portal/data/
[2026-10-11 03:36:27 UTC] Pipeline complete in 38s
[2026-10-12 03:59:47 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-12 04:00:32 UTC]   Extracted Deals: 4418 records
[2026-10-12 04:00:32 UTC]   Extracted Solutions: 129 records
[2026-10-12 04:00:32 UTC]   Extracted Products: 4 records
[2026-10-12 04:00:32 UTC]   Extracted Accounts: 2373 records
[2026-10-12 04:00:32 UTC]   Extracted Forms: 24 records
[2026-10-12 04:00:32 UTC]   Extracted Training_Plans: 167 records
[2026-10-12 04:00:32 UTC]   Transformed PH: applicants=769 graduates=586
[2026-10-12 04:00:32 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-12 04:00:32 UTC]   Transformed KR: applicants=204 graduates=176
[2026-10-12 04:00:32 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-12 04:00:32 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-12 04:00:32 UTC]   dashboard_data.json written (2025.2 KB)
[2026-10-12 04:00:32 UTC]   dashboard_data.json synced to portal/data/
[2026-10-12 04:00:32 UTC] Pipeline complete in 45s
[2026-10-13 05:09:17 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-13 05:10:04 UTC]   Extracted Deals: 4419 records
[2026-10-13 05:10:04 UTC]   Extracted Solutions: 129 records
[2026-10-13 05:10:04 UTC]   Extracted Products: 4 records
[2026-10-13 05:10:04 UTC]   Extracted Accounts: 2374 records
[2026-10-13 05:10:04 UTC]   Extracted Forms: 24 records
[2026-10-13 05:10:04 UTC]   Extracted Training_Plans: 167 records
[2026-10-13 05:10:04 UTC]   Transformed PH: applicants=769 graduates=588
[2026-10-13 05:10:04 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-13 05:10:04 UTC]   Transformed KR: applicants=205 graduates=176
[2026-10-13 05:10:04 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-13 05:10:04 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-13 05:10:05 UTC]   dashboard_data.json written (2028.5 KB)
[2026-10-13 05:10:05 UTC]   dashboard_data.json synced to portal/data/
[2026-10-13 05:10:05 UTC] Pipeline complete in 47s
[2026-10-14 03:15:43 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-14 03:16:28 UTC]   Extracted Deals: 4421 records
[2026-10-14 03:16:28 UTC]   Extracted Solutions: 129 records
[2026-10-14 03:16:28 UTC]   Extracted Products: 4 records
[2026-10-14 03:16:28 UTC]   Extracted Accounts: 2374 records
[2026-10-14 03:16:28 UTC]   Extracted Forms: 24 records
[2026-10-14 03:16:28 UTC]   Extracted Training_Plans: 167 records
[2026-10-14 03:16:29 UTC]   Transformed PH: applicants=769 graduates=589
[2026-10-14 03:16:29 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-14 03:16:29 UTC]   Transformed KR: applicants=207 graduates=176
[2026-10-14 03:16:29 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-14 03:16:29 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-14 03:16:29 UTC]   dashboard_data.json written (2029.5 KB)
[2026-10-14 03:16:29 UTC]   dashboard_data.json synced to portal/data/
[2026-10-14 03:16:29 UTC] Pipeline complete in 45s
[2026-10-15 02:54:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-15 02:54:44 UTC]   Extracted Deals: 4422 records
[2026-10-15 02:54:44 UTC]   Extracted Solutions: 129 records
[2026-10-15 02:54:44 UTC]   Extracted Products: 4 records
[2026-10-15 02:54:44 UTC]   Extracted Accounts: 2374 records
[2026-10-15 02:54:44 UTC]   Extracted Forms: 24 records
[2026-10-15 02:54:44 UTC]   Extracted Training_Plans: 167 records
[2026-10-15 02:54:44 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-15 02:54:44 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-15 02:54:44 UTC]   Transformed KR: applicants=208 graduates=176
[2026-10-15 02:54:44 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-15 02:54:44 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-15 02:54:44 UTC]   dashboard_data.json written (2033.3 KB)
[2026-10-15 02:54:44 UTC]   dashboard_data.json synced to portal/data/
[2026-10-15 02:54:44 UTC] Pipeline complete in 43s
[2026-10-16 02:51:46 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-16 02:52:30 UTC]   Extracted Deals: 4425 records
[2026-10-16 02:52:30 UTC]   Extracted Solutions: 129 records
[2026-10-16 02:52:30 UTC]   Extracted Products: 4 records
[2026-10-16 02:52:30 UTC]   Extracted Accounts: 2377 records
[2026-10-16 02:52:30 UTC]   Extracted Forms: 24 records
[2026-10-16 02:52:30 UTC]   Extracted Training_Plans: 167 records
[2026-10-16 02:52:30 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-16 02:52:30 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-16 02:52:30 UTC]   Transformed KR: applicants=211 graduates=176
[2026-10-16 02:52:30 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-16 02:52:30 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-16 02:52:30 UTC]   dashboard_data.json written (2034.3 KB)
[2026-10-16 02:52:30 UTC]   dashboard_data.json synced to portal/data/
[2026-10-16 02:52:30 UTC] Pipeline complete in 43s
[2026-10-17 02:43:19 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-17 02:44:02 UTC]   Extracted Deals: 4427 records
[2026-10-17 02:44:02 UTC]   Extracted Solutions: 129 records
[2026-10-17 02:44:02 UTC]   Extracted Products: 4 records
[2026-10-17 02:44:02 UTC]   Extracted Accounts: 2379 records
[2026-10-17 02:44:02 UTC]   Extracted Forms: 24 records
[2026-10-17 02:44:02 UTC]   Extracted Training_Plans: 167 records
[2026-10-17 02:44:02 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-17 02:44:02 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-17 02:44:02 UTC]   Transformed KR: applicants=213 graduates=176
[2026-10-17 02:44:02 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-17 02:44:02 UTC]   Transformed backbone: applicants=612 graduates=240
[2026-10-17 02:44:02 UTC]   dashboard_data.json written (2034.6 KB)
[2026-10-17 02:44:02 UTC]   dashboard_data.json synced to portal/data/
[2026-10-17 02:44:02 UTC] Pipeline complete in 43s
[2026-10-18 02:44:44 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-18 02:45:23 UTC]   Extracted Deals: 4428 records
[2026-10-18 02:45:23 UTC]   Extracted Solutions: 129 records
[2026-10-18 02:45:23 UTC]   Extracted Products: 4 records
[2026-10-18 02:45:23 UTC]   Extracted Accounts: 2379 records
[2026-10-18 02:45:23 UTC]   Extracted Forms: 24 records
[2026-10-18 02:45:23 UTC]   Extracted Training_Plans: 167 records
[2026-10-18 02:45:23 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-18 02:45:23 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-18 02:45:23 UTC]   Transformed KR: applicants=213 graduates=176
[2026-10-18 02:45:23 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-18 02:45:23 UTC]   Transformed backbone: applicants=613 graduates=263
[2026-10-18 02:45:23 UTC]   dashboard_data.json written (2069.9 KB)
[2026-10-18 02:45:23 UTC]   dashboard_data.json synced to portal/data/
[2026-10-18 02:45:23 UTC] Pipeline complete in 39s
[2026-10-19 02:57:49 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-19 02:58:30 UTC]   Extracted Deals: 4428 records
[2026-10-19 02:58:30 UTC]   Extracted Solutions: 129 records
[2026-10-19 02:58:30 UTC]   Extracted Products: 4 records
[2026-10-19 02:58:30 UTC]   Extracted Accounts: 2379 records
[2026-10-19 02:58:30 UTC]   Extracted Forms: 24 records
[2026-10-19 02:58:30 UTC]   Extracted Training_Plans: 167 records
[2026-10-19 02:58:31 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-19 02:58:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-19 02:58:31 UTC]   Transformed KR: applicants=213 graduates=176
[2026-10-19 02:58:31 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-19 02:58:31 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-19 02:58:31 UTC]   dashboard_data.json written (2071.8 KB)
[2026-10-19 02:58:31 UTC]   dashboard_data.json synced to portal/data/
[2026-10-19 02:58:31 UTC] Pipeline complete in 41s
[2026-10-20 03:07:40 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-20 03:08:21 UTC]   Extracted Deals: 4428 records
[2026-10-20 03:08:21 UTC]   Extracted Solutions: 129 records
[2026-10-20 03:08:21 UTC]   Extracted Products: 4 records
[2026-10-20 03:08:21 UTC]   Extracted Accounts: 2379 records
[2026-10-20 03:08:21 UTC]   Extracted Forms: 24 records
[2026-10-20 03:08:21 UTC]   Extracted Training_Plans: 167 records
[2026-10-20 03:08:21 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-20 03:08:21 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-20 03:08:21 UTC]   Transformed KR: applicants=213 graduates=176
[2026-10-20 03:08:21 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-20 03:08:21 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-20 03:08:21 UTC]   dashboard_data.json written (2071.8 KB)
[2026-10-20 03:08:21 UTC]   dashboard_data.json synced to portal/data/
[2026-10-20 03:08:21 UTC] Pipeline complete in 41s
[2026-10-21 03:01:56 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-21 03:02:35 UTC]   Extracted Deals: 4428 records
[2026-10-21 03:02:35 UTC]   Extracted Solutions: 131 records
[2026-10-21 03:02:35 UTC]   Extracted Products: 4 records
[2026-10-21 03:02:35 UTC]   Extracted Accounts: 2379 records
[2026-10-21 03:02:35 UTC]   Extracted Forms: 24 records
[2026-10-21 03:02:35 UTC]   Extracted Training_Plans: 167 records
[2026-10-21 03:02:35 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-21 03:02:35 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-21 03:02:35 UTC]   Transformed KR: applicants=213 graduates=176
[2026-10-21 03:02:35 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-21 03:02:35 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-21 03:02:35 UTC]   dashboard_data.json written (2074.3 KB)
[2026-10-21 03:02:35 UTC]   dashboard_data.json synced to portal/data/
[2026-10-21 03:02:35 UTC] Pipeline complete in 38s
[2026-10-22 03:00:44 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-22 03:01:29 UTC]   Extracted Deals: 4430 records
[2026-10-22 03:01:29 UTC]   Extracted Solutions: 131 records
[2026-10-22 03:01:29 UTC]   Extracted Products: 4 records
[2026-10-22 03:01:29 UTC]   Extracted Accounts: 2379 records
[2026-10-22 03:01:29 UTC]   Extracted Forms: 24 records
[2026-10-22 03:01:29 UTC]   Extracted Training_Plans: 167 records
[2026-10-22 03:01:29 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-22 03:01:29 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-22 03:01:29 UTC]   Transformed KR: applicants=215 graduates=178
[2026-10-22 03:01:29 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-22 03:01:29 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-22 03:01:29 UTC]   dashboard_data.json written (2079.4 KB)
[2026-10-22 03:01:29 UTC]   dashboard_data.json synced to portal/data/
[2026-10-22 03:01:29 UTC] Pipeline complete in 44s
[2026-10-23 03:04:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-23 03:05:35 UTC]   Extracted Deals: 4433 records
[2026-10-23 03:05:35 UTC]   Extracted Solutions: 131 records
[2026-10-23 03:05:35 UTC]   Extracted Products: 4 records
[2026-10-23 03:05:35 UTC]   Extracted Accounts: 2380 records
[2026-10-23 03:05:35 UTC]   Extracted Forms: 24 records
[2026-10-23 03:05:35 UTC]   Extracted Training_Plans: 167 records
[2026-10-23 03:05:35 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-23 03:05:35 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-23 03:05:35 UTC]   Transformed KR: applicants=218 graduates=180
[2026-10-23 03:05:35 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-23 03:05:35 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-23 03:05:35 UTC]   dashboard_data.json written (2081.9 KB)
[2026-10-23 03:05:35 UTC]   dashboard_data.json synced to portal/data/
[2026-10-23 03:05:35 UTC] Pipeline complete in 43s
[2026-10-24 03:00:59 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-24 03:01:42 UTC]   Extracted Deals: 4434 records
[2026-10-24 03:01:42 UTC]   Extracted Solutions: 131 records
[2026-10-24 03:01:42 UTC]   Extracted Products: 4 records
[2026-10-24 03:01:42 UTC]   Extracted Accounts: 2381 records
[2026-10-24 03:01:42 UTC]   Extracted Forms: 24 records
[2026-10-24 03:01:42 UTC]   Extracted Training_Plans: 167 records
[2026-10-24 03:01:43 UTC]   Transformed PH: applicants=769 graduates=591
[2026-10-24 03:01:43 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-24 03:01:43 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-24 03:01:43 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-24 03:01:43 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-24 03:01:43 UTC]   dashboard_data.json written (2081.9 KB)
[2026-10-24 03:01:43 UTC]   dashboard_data.json synced to portal/data/
[2026-10-24 03:01:43 UTC] Pipeline complete in 43s
[2026-10-25 02:54:31 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-25 02:55:12 UTC]   Extracted Deals: 4445 records
[2026-10-25 02:55:12 UTC]   Extracted Solutions: 131 records
[2026-10-25 02:55:12 UTC]   Extracted Products: 4 records
[2026-10-25 02:55:12 UTC]   Extracted Accounts: 2381 records
[2026-10-25 02:55:12 UTC]   Extracted Forms: 24 records
[2026-10-25 02:55:12 UTC]   Extracted Training_Plans: 167 records
[2026-10-25 02:55:12 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-25 02:55:12 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-25 02:55:12 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-25 02:55:12 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-25 02:55:12 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-25 02:55:13 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-25 02:55:13 UTC]   dashboard_data.json synced to portal/data/
[2026-10-25 02:55:13 UTC] Pipeline complete in 41s

## [2026-10-26] Portal data source switched back to the daily GitHub Actions copy

Found the live portal showing data from 2026-08-09: `portal/js/app.js` loaded
only from Catalyst `crm-proxy/dashboard-data`, which serves the File Store copy
uploaded by Catalyst `pipeline-job`, and that upload hasn't happened since
2026-08-09. Meanwhile the GitHub Actions workflow (`daily-deploy.yml`) has run
successfully every day (latest 2026-10-25) and deploys a fresh
`portal/data/dashboard_data.json` with the portal to Cloudflare Pages.

`app.js` now loads `data/dashboard_data.json` (same origin) first and falls
back to the Catalyst endpoint only if that fails. Verified locally in Chromium:
index, PH portal and backbone render the 2026-10-25 data with no JS errors.
Still open: why Catalyst `pipeline-job` stopped uploading (check its logs and
cron in the Catalyst console).
[2026-10-26 02:53:22 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-26 02:54:04 UTC]   Extracted Deals: 4445 records
[2026-10-26 02:54:04 UTC]   Extracted Solutions: 131 records
[2026-10-26 02:54:04 UTC]   Extracted Products: 4 records
[2026-10-26 02:54:04 UTC]   Extracted Accounts: 2381 records
[2026-10-26 02:54:04 UTC]   Extracted Forms: 24 records
[2026-10-26 02:54:04 UTC]   Extracted Training_Plans: 167 records
[2026-10-26 02:54:04 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-26 02:54:04 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-26 02:54:04 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-26 02:54:04 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-26 02:54:04 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-26 02:54:04 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-26 02:54:04 UTC]   dashboard_data.json synced to portal/data/
[2026-10-26 02:54:04 UTC] Pipeline complete in 42s
[2026-10-26 05:46:23 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-26 05:47:08 UTC]   Extracted Deals: 4445 records
[2026-10-26 05:47:08 UTC]   Extracted Solutions: 131 records
[2026-10-26 05:47:08 UTC]   Extracted Products: 4 records
[2026-10-26 05:47:08 UTC]   Extracted Accounts: 2381 records
[2026-10-26 05:47:08 UTC]   Extracted Forms: 24 records
[2026-10-26 05:47:08 UTC]   Extracted Training_Plans: 167 records
[2026-10-26 05:47:08 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-26 05:47:08 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-26 05:47:08 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-26 05:47:08 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-26 05:47:08 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-26 05:47:08 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-26 05:47:08 UTC]   dashboard_data.json synced to portal/data/
[2026-10-26 05:47:08 UTC] Pipeline complete in 45s

## [2026-10-26] Hid the "Training Forms" portal tab

Hid the tab in `portal/portal.html` and `portal/backbone.html` (`style="display:none"`
on the nav link; section markup and `renderTrainingFormsTab()` left intact).
Reason: Create Training builds post-survey links as `trainingsurvey-<country>.html`,
but only `trainingsurvey-ph.html` exists, so PK/KR/ID/Regional survey links 404.
Restore by removing the inline style once those survey pages exist.
[2026-10-26 06:03:12 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-26 06:03:54 UTC]   Extracted Deals: 4445 records
[2026-10-26 06:03:54 UTC]   Extracted Solutions: 131 records
[2026-10-26 06:03:54 UTC]   Extracted Products: 4 records
[2026-10-26 06:03:54 UTC]   Extracted Accounts: 2381 records
[2026-10-26 06:03:54 UTC]   Extracted Forms: 24 records
[2026-10-26 06:03:54 UTC]   Extracted Training_Plans: 167 records
[2026-10-26 06:03:54 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-26 06:03:54 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-26 06:03:54 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-26 06:03:54 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-26 06:03:54 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-26 06:03:54 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-26 06:03:54 UTC]   dashboard_data.json synced to portal/data/
[2026-10-26 06:03:54 UTC] Pipeline complete in 42s
[2026-10-27 03:26:18 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-27 03:27:00 UTC]   Extracted Deals: 4445 records
[2026-10-27 03:27:00 UTC]   Extracted Solutions: 131 records
[2026-10-27 03:27:00 UTC]   Extracted Products: 4 records
[2026-10-27 03:27:00 UTC]   Extracted Accounts: 2381 records
[2026-10-27 03:27:00 UTC]   Extracted Forms: 24 records
[2026-10-27 03:27:00 UTC]   Extracted Training_Plans: 167 records
[2026-10-27 03:27:00 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-27 03:27:00 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-27 03:27:00 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-27 03:27:00 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-27 03:27:00 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-27 03:27:00 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-27 03:27:00 UTC]   dashboard_data.json synced to portal/data/
[2026-10-27 03:27:00 UTC] Pipeline complete in 42s
[2026-10-28 03:42:25 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-28 03:43:06 UTC]   Extracted Deals: 4445 records
[2026-10-28 03:43:06 UTC]   Extracted Solutions: 131 records
[2026-10-28 03:43:06 UTC]   Extracted Products: 4 records
[2026-10-28 03:43:06 UTC]   Extracted Accounts: 2381 records
[2026-10-28 03:43:06 UTC]   Extracted Forms: 24 records
[2026-10-28 03:43:06 UTC]   Extracted Training_Plans: 167 records
[2026-10-28 03:43:07 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-28 03:43:07 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-28 03:43:07 UTC]   Transformed KR: applicants=219 graduates=180
[2026-10-28 03:43:07 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-28 03:43:07 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-28 03:43:07 UTC]   dashboard_data.json written (2094.3 KB)
[2026-10-28 03:43:07 UTC]   dashboard_data.json synced to portal/data/
[2026-10-28 03:43:07 UTC] Pipeline complete in 41s
[2026-10-29 04:03:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-29 04:03:46 UTC]   Extracted Deals: 4448 records
[2026-10-29 04:03:46 UTC]   Extracted Solutions: 131 records
[2026-10-29 04:03:46 UTC]   Extracted Products: 4 records
[2026-10-29 04:03:46 UTC]   Extracted Accounts: 2381 records
[2026-10-29 04:03:46 UTC]   Extracted Forms: 24 records
[2026-10-29 04:03:46 UTC]   Extracted Training_Plans: 167 records
[2026-10-29 04:03:47 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-29 04:03:47 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-29 04:03:47 UTC]   Transformed KR: applicants=222 graduates=183
[2026-10-29 04:03:47 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-29 04:03:47 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-29 04:03:47 UTC]   dashboard_data.json written (2096.6 KB)
[2026-10-29 04:03:47 UTC]   dashboard_data.json synced to portal/data/
[2026-10-29 04:03:47 UTC] Pipeline complete in 43s
[2026-10-30 04:04:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-30 04:04:44 UTC]   Extracted Deals: 4448 records
[2026-10-30 04:04:44 UTC]   Extracted Solutions: 131 records
[2026-10-30 04:04:44 UTC]   Extracted Products: 4 records
[2026-10-30 04:04:44 UTC]   Extracted Accounts: 2381 records
[2026-10-30 04:04:44 UTC]   Extracted Forms: 24 records
[2026-10-30 04:04:44 UTC]   Extracted Training_Plans: 167 records
[2026-10-30 04:04:44 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-30 04:04:44 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-30 04:04:44 UTC]   Transformed KR: applicants=222 graduates=183
[2026-10-30 04:04:44 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-30 04:04:44 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-30 04:04:44 UTC]   dashboard_data.json written (2096.6 KB)
[2026-10-30 04:04:44 UTC]   dashboard_data.json synced to portal/data/
[2026-10-30 04:04:44 UTC] Pipeline complete in 41s
[2026-10-31 03:48:41 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-10-31 03:49:19 UTC]   Extracted Deals: 4448 records
[2026-10-31 03:49:19 UTC]   Extracted Solutions: 131 records
[2026-10-31 03:49:19 UTC]   Extracted Products: 4 records
[2026-10-31 03:49:19 UTC]   Extracted Accounts: 2381 records
[2026-10-31 03:49:19 UTC]   Extracted Forms: 24 records
[2026-10-31 03:49:19 UTC]   Extracted Training_Plans: 167 records
[2026-10-31 03:49:19 UTC]   Transformed PH: applicants=780 graduates=602
[2026-10-31 03:49:19 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-10-31 03:49:19 UTC]   Transformed KR: applicants=222 graduates=183
[2026-10-31 03:49:19 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-10-31 03:49:19 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-10-31 03:49:19 UTC]   dashboard_data.json written (2096.6 KB)
[2026-10-31 03:49:19 UTC]   dashboard_data.json synced to portal/data/
[2026-10-31 03:49:19 UTC] Pipeline complete in 38s
[2026-11-01 03:57:29 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-01 03:58:09 UTC]   Extracted Deals: 4448 records
[2026-11-01 03:58:09 UTC]   Extracted Solutions: 131 records
[2026-11-01 03:58:09 UTC]   Extracted Products: 4 records
[2026-11-01 03:58:09 UTC]   Extracted Accounts: 2381 records
[2026-11-01 03:58:09 UTC]   Extracted Forms: 24 records
[2026-11-01 03:58:09 UTC]   Extracted Training_Plans: 167 records
[2026-11-01 03:58:09 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-01 03:58:09 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-01 03:58:09 UTC]   Transformed KR: applicants=222 graduates=183
[2026-11-01 03:58:09 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-01 03:58:09 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-01 03:58:09 UTC]   dashboard_data.json written (2096.6 KB)
[2026-11-01 03:58:09 UTC]   dashboard_data.json synced to portal/data/
[2026-11-01 03:58:09 UTC] Pipeline complete in 40s
[2026-11-02 04:00:47 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-02 04:01:31 UTC]   Extracted Deals: 4448 records
[2026-11-02 04:01:31 UTC]   Extracted Solutions: 131 records
[2026-11-02 04:01:31 UTC]   Extracted Products: 4 records
[2026-11-02 04:01:31 UTC]   Extracted Accounts: 2381 records
[2026-11-02 04:01:31 UTC]   Extracted Forms: 24 records
[2026-11-02 04:01:31 UTC]   Extracted Training_Plans: 167 records
[2026-11-02 04:01:31 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-02 04:01:31 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-02 04:01:31 UTC]   Transformed KR: applicants=222 graduates=183
[2026-11-02 04:01:31 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-02 04:01:31 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-02 04:01:31 UTC]   dashboard_data.json written (2096.6 KB)
[2026-11-02 04:01:31 UTC]   dashboard_data.json synced to portal/data/
[2026-11-02 04:01:31 UTC] Pipeline complete in 43s
[2026-11-03 05:02:07 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-03 05:02:51 UTC]   Extracted Deals: 4448 records
[2026-11-03 05:02:51 UTC]   Extracted Solutions: 132 records
[2026-11-03 05:02:51 UTC]   Extracted Products: 4 records
[2026-11-03 05:02:51 UTC]   Extracted Accounts: 2381 records
[2026-11-03 05:02:51 UTC]   Extracted Forms: 24 records
[2026-11-03 05:02:51 UTC]   Extracted Training_Plans: 167 records
[2026-11-03 05:02:51 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-03 05:02:51 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-03 05:02:51 UTC]   Transformed KR: applicants=222 graduates=183
[2026-11-03 05:02:51 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-03 05:02:51 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-03 05:02:51 UTC]   dashboard_data.json written (2097.5 KB)
[2026-11-03 05:02:51 UTC]   dashboard_data.json synced to portal/data/
[2026-11-03 05:02:51 UTC] Pipeline complete in 44s
[2026-11-04 04:35:05 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-04 04:35:52 UTC]   Extracted Deals: 4448 records
[2026-11-04 04:35:52 UTC]   Extracted Solutions: 132 records
[2026-11-04 04:35:52 UTC]   Extracted Products: 4 records
[2026-11-04 04:35:52 UTC]   Extracted Accounts: 2381 records
[2026-11-04 04:35:52 UTC]   Extracted Forms: 24 records
[2026-11-04 04:35:52 UTC]   Extracted Training_Plans: 167 records
[2026-11-04 04:35:52 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-04 04:35:52 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-04 04:35:52 UTC]   Transformed KR: applicants=222 graduates=183
[2026-11-04 04:35:52 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-04 04:35:52 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-04 04:35:52 UTC]   dashboard_data.json written (2097.5 KB)
[2026-11-04 04:35:52 UTC]   dashboard_data.json synced to portal/data/
[2026-11-04 04:35:52 UTC] Pipeline complete in 46s
[2026-11-05 04:50:11 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-05 04:50:55 UTC]   Extracted Deals: 4450 records
[2026-11-05 04:50:55 UTC]   Extracted Solutions: 135 records
[2026-11-05 04:50:55 UTC]   Extracted Products: 4 records
[2026-11-05 04:50:55 UTC]   Extracted Accounts: 2382 records
[2026-11-05 04:50:55 UTC]   Extracted Forms: 24 records
[2026-11-05 04:50:55 UTC]   Extracted Training_Plans: 167 records
[2026-11-05 04:50:55 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-05 04:50:55 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-05 04:50:55 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-05 04:50:55 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-05 04:50:55 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-05 04:50:55 UTC]   dashboard_data.json written (2101.0 KB)
[2026-11-05 04:50:55 UTC]   dashboard_data.json synced to portal/data/
[2026-11-05 04:50:55 UTC] Pipeline complete in 43s
[2026-11-06 04:49:56 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-06 04:50:35 UTC]   Extracted Deals: 4450 records
[2026-11-06 04:50:35 UTC]   Extracted Solutions: 136 records
[2026-11-06 04:50:35 UTC]   Extracted Products: 4 records
[2026-11-06 04:50:35 UTC]   Extracted Accounts: 2382 records
[2026-11-06 04:50:35 UTC]   Extracted Forms: 24 records
[2026-11-06 04:50:35 UTC]   Extracted Training_Plans: 167 records
[2026-11-06 04:50:36 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-06 04:50:36 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-06 04:50:36 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-06 04:50:36 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-06 04:50:36 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-06 04:50:36 UTC]   dashboard_data.json written (2102.0 KB)
[2026-11-06 04:50:36 UTC]   dashboard_data.json synced to portal/data/
[2026-11-06 04:50:36 UTC] Pipeline complete in 39s
[2026-11-07 04:19:18 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-07 04:19:57 UTC]   Extracted Deals: 4450 records
[2026-11-07 04:19:57 UTC]   Extracted Solutions: 136 records
[2026-11-07 04:19:57 UTC]   Extracted Products: 4 records
[2026-11-07 04:19:57 UTC]   Extracted Accounts: 2382 records
[2026-11-07 04:19:57 UTC]   Extracted Forms: 24 records
[2026-11-07 04:19:57 UTC]   Extracted Training_Plans: 167 records
[2026-11-07 04:19:58 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-07 04:19:58 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-07 04:19:58 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-07 04:19:58 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-07 04:19:58 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-07 04:19:58 UTC]   dashboard_data.json written (2101.7 KB)
[2026-11-07 04:19:58 UTC]   dashboard_data.json synced to portal/data/
[2026-11-07 04:19:58 UTC] Pipeline complete in 40s
[2026-11-08 04:01:38 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-08 04:02:19 UTC]   Extracted Deals: 4450 records
[2026-11-08 04:02:19 UTC]   Extracted Solutions: 136 records
[2026-11-08 04:02:19 UTC]   Extracted Products: 4 records
[2026-11-08 04:02:19 UTC]   Extracted Accounts: 2382 records
[2026-11-08 04:02:19 UTC]   Extracted Forms: 24 records
[2026-11-08 04:02:19 UTC]   Extracted Training_Plans: 167 records
[2026-11-08 04:02:20 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-08 04:02:20 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-08 04:02:20 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-08 04:02:20 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-08 04:02:20 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-08 04:02:20 UTC]   dashboard_data.json written (2101.7 KB)
[2026-11-08 04:02:20 UTC]   dashboard_data.json synced to portal/data/
[2026-11-08 04:02:20 UTC] Pipeline complete in 42s
[2026-11-09 04:17:59 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-09 04:18:41 UTC]   Extracted Deals: 4450 records
[2026-11-09 04:18:41 UTC]   Extracted Solutions: 136 records
[2026-11-09 04:18:41 UTC]   Extracted Products: 4 records
[2026-11-09 04:18:41 UTC]   Extracted Accounts: 2382 records
[2026-11-09 04:18:41 UTC]   Extracted Forms: 24 records
[2026-11-09 04:18:41 UTC]   Extracted Training_Plans: 167 records
[2026-11-09 04:18:41 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-09 04:18:41 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-09 04:18:41 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-09 04:18:41 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-09 04:18:41 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-09 04:18:42 UTC]   dashboard_data.json written (2101.7 KB)
[2026-11-09 04:18:42 UTC]   dashboard_data.json synced to portal/data/
[2026-11-09 04:18:42 UTC] Pipeline complete in 42s
[2026-11-10 05:43:42 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-10 05:44:26 UTC]   Extracted Deals: 4450 records
[2026-11-10 05:44:26 UTC]   Extracted Solutions: 136 records
[2026-11-10 05:44:26 UTC]   Extracted Products: 4 records
[2026-11-10 05:44:26 UTC]   Extracted Accounts: 2382 records
[2026-11-10 05:44:26 UTC]   Extracted Forms: 24 records
[2026-11-10 05:44:26 UTC]   Extracted Training_Plans: 167 records
[2026-11-10 05:44:26 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-10 05:44:26 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-10 05:44:26 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-10 05:44:26 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-10 05:44:26 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-10 05:44:26 UTC]   dashboard_data.json written (2102.3 KB)
[2026-11-10 05:44:26 UTC]   dashboard_data.json synced to portal/data/
[2026-11-10 05:44:26 UTC] Pipeline complete in 43s
[2026-11-11 04:22:13 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-11 04:22:54 UTC]   Extracted Deals: 4451 records
[2026-11-11 04:22:54 UTC]   Extracted Solutions: 136 records
[2026-11-11 04:22:54 UTC]   Extracted Products: 4 records
[2026-11-11 04:22:54 UTC]   Extracted Accounts: 2383 records
[2026-11-11 04:22:54 UTC]   Extracted Forms: 24 records
[2026-11-11 04:22:54 UTC]   Extracted Training_Plans: 167 records
[2026-11-11 04:22:55 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-11 04:22:55 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-11 04:22:55 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-11 04:22:55 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-11 04:22:55 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-11 04:22:55 UTC]   dashboard_data.json written (2102.3 KB)
[2026-11-11 04:22:55 UTC]   dashboard_data.json synced to portal/data/
[2026-11-11 04:22:55 UTC] Pipeline complete in 42s
[2026-11-12 05:29:39 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-12 05:30:22 UTC]   Extracted Deals: 4451 records
[2026-11-12 05:30:22 UTC]   Extracted Solutions: 136 records
[2026-11-12 05:30:22 UTC]   Extracted Products: 4 records
[2026-11-12 05:30:22 UTC]   Extracted Accounts: 2383 records
[2026-11-12 05:30:22 UTC]   Extracted Forms: 24 records
[2026-11-12 05:30:22 UTC]   Extracted Training_Plans: 167 records
[2026-11-12 05:30:22 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-12 05:30:22 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-12 05:30:22 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-12 05:30:22 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-12 05:30:22 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-12 05:30:22 UTC]   dashboard_data.json written (2102.3 KB)
[2026-11-12 05:30:22 UTC]   dashboard_data.json synced to portal/data/
[2026-11-12 05:30:22 UTC] Pipeline complete in 42s
[2026-11-13 04:46:28 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-13 04:47:12 UTC]   Extracted Deals: 4451 records
[2026-11-13 04:47:12 UTC]   Extracted Solutions: 136 records
[2026-11-13 04:47:12 UTC]   Extracted Products: 4 records
[2026-11-13 04:47:12 UTC]   Extracted Accounts: 2383 records
[2026-11-13 04:47:12 UTC]   Extracted Forms: 24 records
[2026-11-13 04:47:12 UTC]   Extracted Training_Plans: 167 records
[2026-11-13 04:47:12 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-13 04:47:12 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-13 04:47:12 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-13 04:47:12 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-13 04:47:12 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-13 04:47:12 UTC]   dashboard_data.json written (2102.3 KB)
[2026-11-13 04:47:12 UTC]   dashboard_data.json synced to portal/data/
[2026-11-13 04:47:12 UTC] Pipeline complete in 44s
[2026-11-14 04:40:36 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-14 04:41:14 UTC]   Extracted Deals: 4451 records
[2026-11-14 04:41:14 UTC]   Extracted Solutions: 136 records
[2026-11-14 04:41:14 UTC]   Extracted Products: 4 records
[2026-11-14 04:41:14 UTC]   Extracted Accounts: 2383 records
[2026-11-14 04:41:14 UTC]   Extracted Forms: 24 records
[2026-11-14 04:41:14 UTC]   Extracted Training_Plans: 167 records
[2026-11-14 04:41:14 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-14 04:41:14 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-14 04:41:14 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-14 04:41:14 UTC]   Transformed ID: applicants=1717 graduates=737
[2026-11-14 04:41:14 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-14 04:41:14 UTC]   dashboard_data.json written (2102.3 KB)
[2026-11-14 04:41:14 UTC]   dashboard_data.json synced to portal/data/
[2026-11-14 04:41:14 UTC] Pipeline complete in 37s
[2026-11-15 04:30:44 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-15 04:31:25 UTC]   Extracted Deals: 4455 records
[2026-11-15 04:31:25 UTC]   Extracted Solutions: 136 records
[2026-11-15 04:31:25 UTC]   Extracted Products: 4 records
[2026-11-15 04:31:25 UTC]   Extracted Accounts: 2383 records
[2026-11-15 04:31:25 UTC]   Extracted Forms: 24 records
[2026-11-15 04:31:25 UTC]   Extracted Training_Plans: 167 records
[2026-11-15 04:31:25 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-15 04:31:25 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-15 04:31:25 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-15 04:31:25 UTC]   Transformed ID: applicants=1721 graduates=741
[2026-11-15 04:31:25 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-15 04:31:25 UTC]   dashboard_data.json written (2106.5 KB)
[2026-11-15 04:31:25 UTC]   dashboard_data.json synced to portal/data/
[2026-11-15 04:31:25 UTC] Pipeline complete in 41s
[2026-11-16 04:27:32 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-16 04:28:10 UTC]   Extracted Deals: 4465 records
[2026-11-16 04:28:10 UTC]   Extracted Solutions: 136 records
[2026-11-16 04:28:10 UTC]   Extracted Products: 4 records
[2026-11-16 04:28:10 UTC]   Extracted Accounts: 2383 records
[2026-11-16 04:28:10 UTC]   Extracted Forms: 24 records
[2026-11-16 04:28:10 UTC]   Extracted Training_Plans: 167 records
[2026-11-16 04:28:10 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-16 04:28:10 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-16 04:28:10 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-16 04:28:10 UTC]   Transformed ID: applicants=1731 graduates=751
[2026-11-16 04:28:10 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-16 04:28:10 UTC]   dashboard_data.json written (2120.5 KB)
[2026-11-16 04:28:10 UTC]   dashboard_data.json synced to portal/data/
[2026-11-16 04:28:10 UTC] Pipeline complete in 38s
[2026-11-17 06:12:53 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-17 06:13:38 UTC]   Extracted Deals: 4468 records
[2026-11-17 06:13:38 UTC]   Extracted Solutions: 136 records
[2026-11-17 06:13:38 UTC]   Extracted Products: 4 records
[2026-11-17 06:13:38 UTC]   Extracted Accounts: 2383 records
[2026-11-17 06:13:38 UTC]   Extracted Forms: 24 records
[2026-11-17 06:13:38 UTC]   Extracted Training_Plans: 167 records
[2026-11-17 06:13:39 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-17 06:13:39 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-17 06:13:39 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-17 06:13:39 UTC]   Transformed ID: applicants=1734 graduates=755
[2026-11-17 06:13:39 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-17 06:13:39 UTC]   dashboard_data.json written (2125.8 KB)
[2026-11-17 06:13:39 UTC]   dashboard_data.json synced to portal/data/
[2026-11-17 06:13:39 UTC] Pipeline complete in 45s
[2026-11-18 05:40:59 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-18 05:41:43 UTC]   Extracted Deals: 4469 records
[2026-11-18 05:41:43 UTC]   Extracted Solutions: 136 records
[2026-11-18 05:41:43 UTC]   Extracted Products: 4 records
[2026-11-18 05:41:43 UTC]   Extracted Accounts: 2383 records
[2026-11-18 05:41:43 UTC]   Extracted Forms: 24 records
[2026-11-18 05:41:43 UTC]   Extracted Training_Plans: 167 records
[2026-11-18 05:41:43 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-18 05:41:43 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-18 05:41:43 UTC]   Transformed KR: applicants=225 graduates=183
[2026-11-18 05:41:43 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-18 05:41:43 UTC]   Transformed backbone: applicants=613 graduates=264
[2026-11-18 05:41:43 UTC]   dashboard_data.json written (2126.6 KB)
[2026-11-18 05:41:43 UTC]   dashboard_data.json synced to portal/data/
[2026-11-18 05:41:43 UTC] Pipeline complete in 44s
[2026-11-19 05:39:37 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-19 05:40:20 UTC]   Extracted Deals: 4469 records
[2026-11-19 05:40:20 UTC]   Extracted Solutions: 136 records
[2026-11-19 05:40:20 UTC]   Extracted Products: 4 records
[2026-11-19 05:40:20 UTC]   Extracted Accounts: 2383 records
[2026-11-19 05:40:20 UTC]   Extracted Forms: 24 records
[2026-11-19 05:40:20 UTC]   Extracted Training_Plans: 167 records
[2026-11-19 05:40:20 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-19 05:40:20 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-19 05:40:20 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-19 05:40:20 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-19 05:40:20 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-19 05:40:20 UTC]   dashboard_data.json written (2127.5 KB)
[2026-11-19 05:40:20 UTC]   dashboard_data.json synced to portal/data/
[2026-11-19 05:40:20 UTC] Pipeline complete in 42s
[2026-11-20 05:28:00 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-20 05:28:47 UTC]   Extracted Deals: 4469 records
[2026-11-20 05:28:47 UTC]   Extracted Solutions: 136 records
[2026-11-20 05:28:47 UTC]   Extracted Products: 4 records
[2026-11-20 05:28:47 UTC]   Extracted Accounts: 2383 records
[2026-11-20 05:28:47 UTC]   Extracted Forms: 24 records
[2026-11-20 05:28:47 UTC]   Extracted Training_Plans: 167 records
[2026-11-20 05:28:47 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-20 05:28:47 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-20 05:28:47 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-20 05:28:47 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-20 05:28:47 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-20 05:28:47 UTC]   dashboard_data.json written (2127.6 KB)
[2026-11-20 05:28:47 UTC]   dashboard_data.json synced to portal/data/
[2026-11-20 05:28:47 UTC] Pipeline complete in 47s
[2026-11-21 05:20:31 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-21 05:21:15 UTC]   Extracted Deals: 4469 records
[2026-11-21 05:21:15 UTC]   Extracted Solutions: 136 records
[2026-11-21 05:21:15 UTC]   Extracted Products: 4 records
[2026-11-21 05:21:15 UTC]   Extracted Accounts: 2383 records
[2026-11-21 05:21:15 UTC]   Extracted Forms: 24 records
[2026-11-21 05:21:15 UTC]   Extracted Training_Plans: 167 records
[2026-11-21 05:21:16 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-21 05:21:16 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-21 05:21:16 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-21 05:21:16 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-21 05:21:16 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-21 05:21:16 UTC]   dashboard_data.json written (2127.6 KB)
[2026-11-21 05:21:16 UTC]   dashboard_data.json synced to portal/data/
[2026-11-21 05:21:16 UTC] Pipeline complete in 44s
[2026-11-22 04:45:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-22 04:46:34 UTC]   Extracted Deals: 4469 records
[2026-11-22 04:46:34 UTC]   Extracted Solutions: 136 records
[2026-11-22 04:46:34 UTC]   Extracted Products: 4 records
[2026-11-22 04:46:34 UTC]   Extracted Accounts: 2383 records
[2026-11-22 04:46:34 UTC]   Extracted Forms: 24 records
[2026-11-22 04:46:34 UTC]   Extracted Training_Plans: 167 records
[2026-11-22 04:46:34 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-22 04:46:34 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-22 04:46:34 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-22 04:46:34 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-22 04:46:34 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-22 04:46:34 UTC]   dashboard_data.json written (2127.6 KB)
[2026-11-22 04:46:34 UTC]   dashboard_data.json synced to portal/data/
[2026-11-22 04:46:34 UTC] Pipeline complete in 43s
[2026-11-23 05:24:35 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 05:25:23 UTC]   Extracted Deals: 4469 records
[2026-11-23 05:25:23 UTC]   Extracted Solutions: 136 records
[2026-11-23 05:25:23 UTC]   Extracted Products: 4 records
[2026-11-23 05:25:23 UTC]   Extracted Accounts: 2383 records
[2026-11-23 05:25:23 UTC]   Extracted Forms: 24 records
[2026-11-23 05:25:23 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 05:25:23 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 05:25:23 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-23 05:25:23 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 05:25:23 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 05:25:23 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 05:25:23 UTC]   dashboard_data.json written (2127.6 KB)
[2026-11-23 05:25:23 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 05:25:23 UTC] Pipeline complete in 48s

[2026-11-23 UTC] Migration to Cloudflare-only (portal.aktivasia.org) — step 1: API moved.
  - Added portal/_worker.js (Cloudflare Pages advanced-mode worker): serves /api/* as the CRM proxy
    (all routes of the old Catalyst crm-proxy, incl. /deals/:id/files upload) and passes everything else to static assets.
  - Same-origin: all 15 portal scripts now use PROXY_BASE="/api" (was the Catalyst URL). app.js no longer falls back to Catalyst.
  - PORTAL_BASE (admin.js, create-training.js) -> https://portal.aktivasia.org.
  - Removed portal/workers/ (old standalone Worker + wrangler.toml; was being served publicly).
  - Writes on non-GET are rejected when the Origin header is a different site.
  - Tested with a stubbed Zoho (12 checks pass). NOT yet tested against live CRM: no credentials in this session.
  - Pending (Gino): add domain in Cloudflare/Porkbun; set Pages secrets ZOHO_CLIENT_ID / ZOHO_CLIENT_SECRET / ZOHO_REFRESH_TOKEN
    (write-scoped token needed for create/edit/stage/apply routes; Catalyst notes say the old token was read-only).
  - Pending (Claude): port monitor-job + reminder-job to scheduled GitHub Actions; retire Catalyst functions; update CLAUDE.md.

[2026-11-23 UTC] 2026 standing page + plan/actual connection analysis.
  - Added portal/standing.html (reads data/dashboard_data.json; per-region trainings, applicants, attended, graduated, open plans; linked from index.html).
  - tools/transform.py: (a) STAGES_ATTENDED now includes "Attended Training" (CRM corrected the typo on 2026-05-04; old spelling kept) — funnel "attended" was under-counted;
    (b) "Phillippines" (CRM Training Plans picklist typo) now maps to PH — all PH plans were being dropped; (c) per-training "attended" added to actual_trainings.
  - Found: Solutions.Training_Title_Plan is a lookup to Training_Plans (CLAUDE.md said text) and Training_Plans.Training_Title_Actual is a separate lookup to Solutions. Only 20/136 trainings linked.
  - Read-only analysis vs ALL TEAMS Calendar sheet -> docs/plan-actual-linking-2026.md and docs/plan-actual-link-updates.csv. NO CRM writes performed.
  - Monitor/reminder job port to file-based state (no Catalyst) is code-complete and smoke-tested with stubs but has NO workflow yet (paused at Gino's request).

[2026-11-24 UTC] CRM WRITE (approved by Gino): set Solutions.Training_Title_Plan on 3 Training records (workflow triggers disabled), read back and verified:
  - Facilitation Skill Workshop (773031000007355005) -> Facilitation skill workshop PPF5 - Nov-25 (773031000008108170)
  - Pado Power Fellowship Batch 6 (773031000011136001) -> Pado Power Fellowship #6 - Jun-26 (773031000008108175)
  - 2026 Pakistan Foundational Traning (773031000010976120) -> Foundational 1.1 (773031000008108186)
  Remaining 5 suggestions in docs/plan-actual-link-updates.csv are NOT applied (awaiting approval).

[2026-11-24 UTC] CRM WRITES (approved by Gino: "update the Zoho base, not the sheet"). Workflow triggers disabled. All returned SUCCESS.
  - Solutions.Training_Title_Plan set on 3 trainings: Facilitation skill workshop PPF7 -> PPF7 - Oct-26; 녹색철강 (GreenSteel) -> Coalition collaboration Y2 GreenSteel Oct-26; Pado Power Fellowship Batch 7 -> #7 - Nov-26.
  - Training_Plans.Status set on 35 plans (source: ALL TEAMS Calendar sheet + Zoho trainings that have ended): 30 Completed, 4 Postponed
    (AA Young Women's YR1, AA Pamitinan YR1, AA Sanayan YR1 -> postponed to Year 2; CSO training for KFEM Y2 #2 Jun-26 -> postponed to October), 1 Cancelled (Belantara 4).
  - NOT written: Belantara Lestara 2026 -> Belantara 7 (medium confidence), Pagbirik Bicol -> Pandayan Bespoke 4 (low); 8 sheet actuals with no Zoho Training record (Kapihan 1, KBF conference, PLS #1 follow-up, Tagpuan 2026, CGC planning, PILCD/CYDO, Strategic meeting, PPF6 workshop).
[2026-11-23 21:19:05 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 21:19:43 UTC]   Extracted Deals: 4469 records
[2026-11-23 21:19:43 UTC]   Extracted Solutions: 136 records
[2026-11-23 21:19:43 UTC]   Extracted Products: 4 records
[2026-11-23 21:19:43 UTC]   Extracted Accounts: 2383 records
[2026-11-23 21:19:43 UTC]   Extracted Forms: 24 records
[2026-11-23 21:19:43 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 21:19:43 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 21:19:43 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-23 21:19:43 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 21:19:43 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 21:19:43 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 21:19:44 UTC]   dashboard_data.json written (2152.6 KB)
[2026-11-23 21:19:44 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 21:19:44 UTC] Pipeline complete in 38s
[2026-11-23 22:00:11 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:00:58 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:00:58 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:00:58 UTC]   Extracted Products: 4 records
[2026-11-23 22:00:58 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:00:58 UTC]   Extracted Forms: 24 records
[2026-11-23 22:00:58 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:00:58 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:00:58 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-23 22:00:58 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:00:58 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:00:58 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:00:58 UTC]   dashboard_data.json written (2207.9 KB)
[2026-11-23 22:00:58 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:00:58 UTC] Pipeline complete in 47s

[2026-11-24 UTC] standing.html redesign (branch only, not yet deployed): SVG icon/ring KPI tiles; barometer split into Trainings (main) vs Other (name rule OTHER_RE — Zoho has no field that separates them: every plan is Activity Type "Training", none has a Training Type);
  graduates = attended (Zoho "Attended Training" or later) so Attended/Still-to-graduate columns removed; sticky region filter + plan kind filter (?region=&kind=); gauge cards click-to-filter.

[2026-11-24 UTC] CRM WRITES (approved by Gino, triggers off, all SUCCESS):
  - Solutions.Training_Title_Plan: Belantara Lestara 2026 -> Belantara 7 (8108152); Youth Leadership Training (PH, 23-24 Oct) -> AA Young Women's Leadership YR 1 - May-26 (8108194).
  - Training_Plans.Status -> Completed on those two plans (AA Young Women's was Postponed).
  - PENDING Gino: which Belantara plan for Belantara x Rhizoma (Jul 14) and Semesta (Jul 22). Karachi Foundational: 27 applications but only 1 at "Attended Training" (19 Still in Applied, 7 Selected) — stages not updated.

[2026-11-24 UTC] CRM WRITES (approved by Gino: "make them all graduated"), triggers off, all SUCCESS, read back and verified:
  - Deals.Stage -> "Graduated or Post Evaluation Completed" for all 27 applications of "Foundational Training in Karachi 2026" (was 19 Still in Applied, 7 Selected, 1 Attended).
  - Deals.Stage -> "Graduated or Post Evaluation Completed" for the 30 applications that were "Attended Training" in "2026 Pakistan Foundational Traning". The 31 "Rejected or Not Attended" and 1 "Still in Applied" were NOT changed.
  - Graduate_Date was NOT set on these 57 Deals (reminder-job P1/P2 and monitor-job key off Graduate_Date; tools/backfill_graduate_date.py would fill it from Training.End_Date).
[2026-11-23 22:12:07 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:12:54 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:12:54 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:12:54 UTC]   Extracted Products: 4 records
[2026-11-23 22:12:54 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:12:54 UTC]   Extracted Forms: 24 records
[2026-11-23 22:12:54 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:12:54 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:12:54 UTC]   Transformed PK: applicants=1097 graduates=281
[2026-11-23 22:12:54 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:12:54 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:12:54 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:12:54 UTC]   dashboard_data.json written (2207.9 KB)
[2026-11-23 22:12:54 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:12:54 UTC] Pipeline complete in 46s

[2026-11-24 UTC] CRM WRITES (approved by Gino), triggers off, all SUCCESS:
  - Solutions.Training_Title_Plan: Belantara x Rhizoma (14-18 Jul) and Semesta (22-26 Jul) -> Belantara 5 (8108150, Oct-26), the nearest still-planned Belantara plan (Belantara 4 / Jun-26 is Cancelled). Training_Plans.Status of Belantara 5 -> Completed.
  - Deals.Graduate_Date set for the 57 Pakistan graduates: Karachi (27) = 2026-01-04, May Foundational (30) = 2026-05-17 (= each training's End_Date, same rule as tools/backfill_graduate_date.py). No existing Graduate_Date was overwritten (checked first).
[2026-11-23 22:28:40 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:29:21 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:29:21 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:29:21 UTC]   Extracted Products: 4 records
[2026-11-23 22:29:21 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:29:21 UTC]   Extracted Forms: 24 records
[2026-11-23 22:29:21 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:29:21 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:29:21 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-23 22:29:21 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:29:21 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:29:21 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:29:21 UTC]   dashboard_data.json written (2208.6 KB)
[2026-11-23 22:29:21 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:29:21 UTC] Pipeline complete in 41s
[2026-11-23 22:36:43 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:37:30 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:37:30 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:37:30 UTC]   Extracted Products: 4 records
[2026-11-23 22:37:30 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:37:30 UTC]   Extracted Forms: 24 records
[2026-11-23 22:37:30 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:37:31 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:37:31 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-23 22:37:31 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:37:31 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:37:31 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:37:31 UTC]   dashboard_data.json written (2209.3 KB)
[2026-11-23 22:37:31 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:37:31 UTC] Pipeline complete in 47s
[2026-11-23 22:41:52 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:42:35 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:42:35 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:42:35 UTC]   Extracted Products: 4 records
[2026-11-23 22:42:35 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:42:35 UTC]   Extracted Forms: 24 records
[2026-11-23 22:42:35 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:42:35 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:42:35 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-23 22:42:35 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:42:35 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:42:35 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:42:35 UTC]   dashboard_data.json written (2209.3 KB)
[2026-11-23 22:42:35 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:42:35 UTC] Pipeline complete in 43s

[2026-11-24 UTC] CRM WRITES (approved by Gino: "Semesta and Belantara x Rhizoma are two different Belantaras, connect the Rhizomas in Belantara 4"), triggers off, SUCCESS:
  - Solutions.Training_Title_Plan: Belantara x Rhizoma (773031000012134012) -> Belantara 4 (773031000008108148); Training_Plans.Status of Belantara 4 Cancelled -> Completed. Semesta stays on Belantara 5.
  standing.html: flags now only on barometer titles + region filter buttons (removed from tables).
[2026-11-23 22:44:31 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-23 22:45:19 UTC]   Extracted Deals: 4469 records
[2026-11-23 22:45:19 UTC]   Extracted Solutions: 136 records
[2026-11-23 22:45:19 UTC]   Extracted Products: 4 records
[2026-11-23 22:45:19 UTC]   Extracted Accounts: 2383 records
[2026-11-23 22:45:19 UTC]   Extracted Forms: 24 records
[2026-11-23 22:45:19 UTC]   Extracted Training_Plans: 167 records
[2026-11-23 22:45:19 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-23 22:45:19 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-23 22:45:19 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-23 22:45:19 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-23 22:45:19 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-23 22:45:19 UTC]   dashboard_data.json written (2209.3 KB)
[2026-11-23 22:45:19 UTC]   dashboard_data.json synced to portal/data/
[2026-11-23 22:45:19 UTC] Pipeline complete in 48s

[2026-11-24 UTC] standing.html: barometer "Graduates" chip now uses the same basis as the top tile (graduates of trainings that STARTED in the selected year, planned or not) — previously it summed actuals linked to 2026-dated plans (347 = 234 held in 2026 + 113 held in 2025, missing 30 from trainings with no plan). All three places now show 264. "Of target" counts only trainings held in the selected year.
[2026-11-24 01:21:56 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 01:22:38 UTC]   Extracted Deals: 4469 records
[2026-11-24 01:22:38 UTC]   Extracted Solutions: 136 records
[2026-11-24 01:22:38 UTC]   Extracted Products: 4 records
[2026-11-24 01:22:38 UTC]   Extracted Accounts: 2383 records
[2026-11-24 01:22:38 UTC]   Extracted Forms: 24 records
[2026-11-24 01:22:38 UTC]   Extracted Training_Plans: 167 records
[2026-11-24 01:22:38 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 01:22:38 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 01:22:38 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 01:22:38 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 01:22:38 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 01:22:39 UTC]   dashboard_data.json written (2209.3 KB)
[2026-11-24 01:22:39 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 01:22:39 UTC] Pipeline complete in 42s

[2026-11-24 UTC] CRM WRITES (approved by Gino), triggers off, all SUCCESS, read back and verified:
  - Training_Plans.End_Date set to the last day of the start month for 77 plans that followed the "starts on the 1st, ends the day before" placeholder pattern (e.g. 2026-04-01 -> 2026-04-30). Left alone: PCC 2024 - Immersive (2024-05-28 -> 2024-05-05).
  - Solutions "Pandayan Foundational Campaign Training (Move as One)" End_Date 2025-03-06 -> 2025-04-06.
  - Earlier today: plan dates Belantara 1 (JAVA) -> Oct-25, TOT 1 (KALIMANTAN) -> Sep-25; removed Training_Title_Plan on UN Women Pandayan, Move as One, and "2025 Pakistan Foundational Training".
[2026-11-24 01:26:18 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 01:26:58 UTC]   Extracted Deals: 4469 records
[2026-11-24 01:26:58 UTC]   Extracted Solutions: 136 records
[2026-11-24 01:26:58 UTC]   Extracted Products: 4 records
[2026-11-24 01:26:58 UTC]   Extracted Accounts: 2383 records
[2026-11-24 01:26:58 UTC]   Extracted Forms: 24 records
[2026-11-24 01:26:58 UTC]   Extracted Training_Plans: 167 records
[2026-11-24 01:26:58 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 01:26:58 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 01:26:58 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 01:26:58 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 01:26:58 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 01:26:58 UTC]   dashboard_data.json written (2209.3 KB)
[2026-11-24 01:26:58 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 01:26:58 UTC] Pipeline complete in 40s

[2026-11-24 UTC] standing.html: Applicants tile now says "applied to those trainings" (not "enrolled"); barometer leaves Postponed plans out of plans-due and target totals and adds a note under each gauge ("3 left: 1 overdue · 2 postponed (not counted)"). Branch only until approved.

[2026-11-24 UTC] standing.html (branch only): removed the misleading graduation rate (graduates ÷ applicants) — Graduates tile and By-region table now show graduates vs target for delivered plans; BKKCAW (event, not a training) is excluded from trainings/applicants/graduates and shown as a note ("+152 added participants") under the tiles and on the Regional card. EVENT_RE in the page lists what counts as an event.
[2026-11-24 02:01:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:01:50 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:01:50 UTC]   Extracted Solutions: 136 records
[2026-11-24 02:01:50 UTC]   Extracted Products: 4 records
[2026-11-24 02:01:50 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:01:50 UTC]   Extracted Forms: 24 records
[2026-11-24 02:01:50 UTC]   Extracted Training_Plans: 167 records
[2026-11-24 02:01:50 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:01:50 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:01:50 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:01:50 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:01:50 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:01:51 UTC]   dashboard_data.json written (2209.0 KB)
[2026-11-24 02:01:51 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:01:51 UTC] Pipeline complete in 47s

[2026-11-24 UTC] CRM WRITES (approved by Gino), triggers off, SUCCESS:
  - Taiwan fellowship split: "2026 Taiwan Campaign Strategy and Organising Fellowship - Refresher" (773031000010976024) -> plan Regional CSO Fellowship 2026 (773031000008108228, Status -> Completed); the Workshop (773031000011220001) stays on Taiwan CSO Fellowship 2026 (773031000008108227).
  - Merging "Feminist Leadership 2026" into "Gender Equity Leadership Program (GELP)": GELP training (773031000008276089) Training_Title_Plan -> GELP plan (773031000008495037). The duplicate plan "Feminist Leadership 2026" (773031000008108223) is NOT yet removed — awaiting Gino's OK to delete (Zoho Recycle Bin).

[2026-11-24 UTC] CRM WRITES (approved by Gino), triggers off, all SUCCESS:
  - DELETED Solutions "Gender Equity Leadership Program - Symposium" (773031000013599001): same program as GELP; verified 0 applications, no target/plan/details first.
  - DELETED Solutions "Climate Finance Training" (773031000012687024): same event as PowerShift Asia; verified 0 applications first. PowerShift Asia (773031000012995021) already had its own full facilitator/venue details; the deleted record only held a draft (3 facilitators, 4 senior/2 peer, 40h, 5 days, "Bangkok (potentially)").
  - Korea trainings linked to plans (Solutions.Training_Title_Plan): Campaign Clinic Climate Action NOW -> Advisory group meeting Y2 #3 - Oct-26; Peer Learning Session 배움나눔터 -> Peer Learning Session #3 - Jul-26; Campaign Clinic IGT -> Alumni Gathering Y2 - Aug-26; Campaign Clinic YSHS KFEM -> Facilitation skill workshop PPF6 - May-26. Those first three plans Status -> Completed.
  - OPEN: delete duplicate plan "Feminist Leadership 2026" (773031000008108223) now that GELP training points to the GELP plan — awaiting OK. OPEN: unplanned trainings (e.g. PowerShift Asia, own Target_Participants 25) vs barometer "of target" — awaiting Gino's clarification.

[2026-11-24 UTC] CRM WRITE (approved by Gino), triggers off, SUCCESS: "Pagbirik: Bicol Youth Campaigner's Training" (773031000013632023) -> plan "Pandayan Bespoke Training 4 YR 1 (15 participants) - Sep-26" (773031000008108214); plan Status -> Completed.

[2026-11-24 UTC] CRM WRITE (approved by Gino: "Okay, delete"), SUCCESS: deleted duplicate plan "Feminist Leadership 2026" (773031000008108223); nothing linked to it (GELP training -> GELP plan 773031000008495037, target 30).
  tools/transform.py: actual_trainings now carry "target" (the training's own Target_Participants) so trainings without a plan (e.g. PowerShift Asia, 25) can count toward the barometer target. Page change pending test on refreshed data. Branch only.

[2026-11-24 UTC] CRM WRITE (approved by Gino), triggers off, SUCCESS — Pakistan plan dates fixed to match the action-plan sheet: Foundational 0.1 -> Dec 2025 (Karachi held Jan 2026 is linked), Foundational 1.1 -> Aug 2026 (May 2026 training linked), Foundational 2.0 -> Feb 2027, Foundational 2.1 -> Jul 2027 (both were wrongly dated 2026). Links verified: Karachi -> 0.1, 2026 Pakistan Foundational -> 1.1.

[2026-11-24 UTC] standing.html: trainings with no plan (e.g. PowerShift Asia, own target 25) now count toward the barometer "of target" and "target for the year" using the training's own Target_Participants (needs the pipeline "target" field, tools/transform.py). On today's data only Regional moves: 97% of 30 -> 98% of 55; All regions 83% -> 85% of 243.
[2026-11-24 02:06:21 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:07:08 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:07:08 UTC]   Extracted Solutions: 136 records
[2026-11-24 02:07:08 UTC]   Extracted Products: 4 records
[2026-11-24 02:07:08 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:07:08 UTC]   Extracted Forms: 24 records
[2026-11-24 02:07:08 UTC]   Extracted Training_Plans: 167 records
[2026-11-24 02:07:08 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:07:08 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:07:08 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:07:08 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:07:08 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:07:08 UTC]   dashboard_data.json written (2209.0 KB)
[2026-11-24 02:07:08 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:07:08 UTC] Pipeline complete in 47s
[2026-11-24 02:15:52 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:16:34 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:16:34 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:16:34 UTC]   Extracted Products: 4 records
[2026-11-24 02:16:34 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:16:34 UTC]   Extracted Forms: 24 records
[2026-11-24 02:16:34 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:16:34 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:16:34 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:16:34 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:16:34 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:16:34 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:16:34 UTC]   dashboard_data.json written (2208.3 KB)
[2026-11-24 02:16:34 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:16:34 UTC] Pipeline complete in 42s
[2026-11-24 02:22:22 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:23:04 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:23:04 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:23:04 UTC]   Extracted Products: 4 records
[2026-11-24 02:23:04 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:23:04 UTC]   Extracted Forms: 24 records
[2026-11-24 02:23:04 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:23:04 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:23:04 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:23:04 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:23:04 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:23:04 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:23:04 UTC]   dashboard_data.json written (2208.3 KB)
[2026-11-24 02:23:04 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:23:04 UTC] Pipeline complete in 42s
[2026-11-24 02:25:07 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:25:49 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:25:49 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:25:49 UTC]   Extracted Products: 4 records
[2026-11-24 02:25:49 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:25:49 UTC]   Extracted Forms: 24 records
[2026-11-24 02:25:49 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:25:49 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:25:49 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:25:49 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:25:49 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:25:49 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:25:49 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:25:49 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:25:49 UTC] Pipeline complete in 41s

- 2026-11-24 02:29Z — standing.html: postponed plans no longer counted in "left"; shown on their own line "N postponed (not counted)". Not yet merged to main.

- 2026-11-24 02:32Z — CRM WRITE (approved by Gino): set Training_Plans.Target_Participants on 14 Philippines plans from the ALL TEAMS Calendar sheet (Tara 25-27 Action Plan): Kapihan 1/4, Tagpuan YR1/YR2, Pandayan Bespoke 1 & 2 (YR1/YR2), YWL YR1/YR2, Pamitinan YR1/YR2 = 15; Sanayan YR1/YR2 = 10. Left blank (blank in sheet): Pandayan Bespoke 3 & 4 (both years), Kapihan 2/3/5/6, Campaign Strategy Projects, Regional events.
[2026-11-24 02:30:50 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:31:34 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:31:34 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:31:34 UTC]   Extracted Products: 4 records
[2026-11-24 02:31:34 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:31:34 UTC]   Extracted Forms: 24 records
[2026-11-24 02:31:34 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:31:35 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:31:35 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:31:35 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:31:35 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:31:35 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:31:35 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:31:35 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:31:35 UTC] Pipeline complete in 44s

- 2026-11-24 02:35Z — standing.html: a delivered plan with no target of its own now uses the targets of the trainings held under it (Regional CSO / Taiwan CSO Fellowship plans: 10 + 10), so Regional reads 75 of 75 instead of 54 of 55. Committed on main, pushed with the next deploy.

- 2026-11-24 02:36Z — CRM WRITE (approved by Gino): Training_Plans.Target_Participants = 15 on Pandayan Bespoke Training 3 & 4 (YR1 + YR2).
[2026-11-24 02:33:06 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:33:53 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:33:53 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:33:53 UTC]   Extracted Products: 4 records
[2026-11-24 02:33:53 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:33:53 UTC]   Extracted Forms: 24 records
[2026-11-24 02:33:53 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:33:53 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:33:53 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:33:53 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:33:53 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:33:53 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:33:53 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:33:53 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:33:53 UTC] Pipeline complete in 47s

- 2026-11-24 02:37Z — standing.html: Regional card drops the second "Other activities" gauge and uses the same thin Other line as the country cards; "Target for the year" now also uses the trainings' own targets when a plan has none.
[2026-11-24 02:36:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:37:12 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:37:12 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:37:12 UTC]   Extracted Products: 4 records
[2026-11-24 02:37:12 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:37:12 UTC]   Extracted Forms: 24 records
[2026-11-24 02:37:12 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:37:12 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:37:12 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:37:12 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:37:12 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:37:12 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:37:12 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:37:12 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:37:12 UTC] Pipeline complete in 48s

- 2026-11-24 02:39Z — standing.html: "Target for the year" = targets of trainings held this year (same basis as "of target") + plans still to deliver; trainings delivered in earlier years (e.g. GreenUnited, Pandayan 1 Baguio) no longer inflate it. All regions: 323 held + still-to-do plans.
[2026-11-24 02:39:35 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:40:16 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:40:16 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:40:16 UTC]   Extracted Products: 4 records
[2026-11-24 02:40:16 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:40:16 UTC]   Extracted Forms: 24 records
[2026-11-24 02:40:16 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:40:16 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:40:16 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:40:16 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:40:16 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:40:16 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:40:16 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:40:16 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:40:16 UTC] Pipeline complete in 40s

- 2026-11-24 02:45Z — standing.html: removed the "Target for the year" line from the All regions and Regional cards (confusing next to "of target").
[2026-11-24 02:41:47 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:42:31 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:42:31 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:42:31 UTC]   Extracted Products: 4 records
[2026-11-24 02:42:31 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:42:31 UTC]   Extracted Forms: 24 records
[2026-11-24 02:42:31 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:42:31 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:42:31 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:42:31 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:42:31 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:42:31 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:42:31 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:42:31 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:42:31 UTC] Pipeline complete in 43s

- 2026-11-24 02:45Z — standing.html: instead of dropping it, the year-target line now reads "Total 2026 target: N participants, including trainings still to be delivered" (All regions 458, Regional 75).
[2026-11-24 02:45:38 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:46:19 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:46:19 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:46:19 UTC]   Extracted Products: 4 records
[2026-11-24 02:46:19 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:46:19 UTC]   Extracted Forms: 24 records
[2026-11-24 02:46:19 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:46:19 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:46:19 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:46:19 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:46:19 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:46:19 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:46:19 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:46:19 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:46:19 UTC] Pipeline complete in 41s
[2026-11-24 02:50:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 02:50:50 UTC]   Extracted Deals: 4469 records
[2026-11-24 02:50:50 UTC]   Extracted Solutions: 134 records
[2026-11-24 02:50:50 UTC]   Extracted Products: 4 records
[2026-11-24 02:50:50 UTC]   Extracted Accounts: 2383 records
[2026-11-24 02:50:50 UTC]   Extracted Forms: 24 records
[2026-11-24 02:50:50 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 02:50:50 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 02:50:50 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 02:50:50 UTC]   Transformed KR: applicants=224 graduates=183
[2026-11-24 02:50:50 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 02:50:50 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 02:50:50 UTC]   dashboard_data.json written (2211.7 KB)
[2026-11-24 02:50:50 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 02:50:50 UTC] Pipeline complete in 41s
[2026-11-24 08:04:01 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-24 08:04:46 UTC]   Extracted Deals: 4470 records
[2026-11-24 08:04:46 UTC]   Extracted Solutions: 134 records
[2026-11-24 08:04:46 UTC]   Extracted Products: 4 records
[2026-11-24 08:04:46 UTC]   Extracted Accounts: 2383 records
[2026-11-24 08:04:46 UTC]   Extracted Forms: 24 records
[2026-11-24 08:04:46 UTC]   Extracted Training_Plans: 166 records
[2026-11-24 08:04:46 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-24 08:04:46 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-24 08:04:46 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-24 08:04:46 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-24 08:04:46 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-24 08:04:46 UTC]   dashboard_data.json written (2212.3 KB)
[2026-11-24 08:04:46 UTC]   dashboard_data.json synced to portal/data/
[2026-11-24 08:04:46 UTC] Pipeline complete in 44s
[2026-11-25 06:41:53 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-25 06:42:38 UTC]   Extracted Deals: 4470 records
[2026-11-25 06:42:38 UTC]   Extracted Solutions: 134 records
[2026-11-25 06:42:38 UTC]   Extracted Products: 4 records
[2026-11-25 06:42:38 UTC]   Extracted Accounts: 2383 records
[2026-11-25 06:42:38 UTC]   Extracted Forms: 24 records
[2026-11-25 06:42:38 UTC]   Extracted Training_Plans: 166 records
[2026-11-25 06:42:38 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-25 06:42:38 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-25 06:42:38 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-25 06:42:38 UTC]   Transformed ID: applicants=1735 graduates=756
[2026-11-25 06:42:38 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-25 06:42:38 UTC]   dashboard_data.json written (2212.2 KB)
[2026-11-25 06:42:38 UTC]   dashboard_data.json synced to portal/data/
[2026-11-25 06:42:38 UTC] Pipeline complete in 45s
[2026-11-25 21:08:24 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-25 21:09:02 UTC]   Extracted Deals: 4511 records
[2026-11-25 21:09:02 UTC]   Extracted Solutions: 136 records
[2026-11-25 21:09:02 UTC]   Extracted Products: 4 records
[2026-11-25 21:09:02 UTC]   Extracted Accounts: 2383 records
[2026-11-25 21:09:02 UTC]   Extracted Forms: 24 records
[2026-11-25 21:09:02 UTC]   Extracted Training_Plans: 166 records
[2026-11-25 21:09:02 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-25 21:09:02 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-25 21:09:02 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-25 21:09:02 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-25 21:09:02 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-25 21:09:02 UTC]   dashboard_data.json written (2251.1 KB)
[2026-11-25 21:09:02 UTC]   dashboard_data.json synced to portal/data/
[2026-11-25 21:09:02 UTC] Pipeline complete in 38s
[2026-11-25 21:35:37 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-25 21:36:19 UTC]   Extracted Deals: 4511 records
[2026-11-25 21:36:19 UTC]   Extracted Solutions: 136 records
[2026-11-25 21:36:19 UTC]   Extracted Products: 4 records
[2026-11-25 21:36:19 UTC]   Extracted Accounts: 2383 records
[2026-11-25 21:36:19 UTC]   Extracted Forms: 24 records
[2026-11-25 21:36:19 UTC]   Extracted Training_Plans: 168 records
[2026-11-25 21:36:19 UTC]   Transformed PH: applicants=780 graduates=602
[2026-11-25 21:36:19 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-25 21:36:19 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-25 21:36:19 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-25 21:36:19 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-25 21:36:19 UTC]   dashboard_data.json written (2253.1 KB)
[2026-11-25 21:36:19 UTC]   dashboard_data.json synced to portal/data/
[2026-11-25 21:36:19 UTC] Pipeline complete in 42s
[2026-11-25 21:47:37 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-25 21:48:17 UTC]   Extracted Deals: 4511 records
[2026-11-25 21:48:17 UTC]   Extracted Solutions: 136 records
[2026-11-25 21:48:17 UTC]   Extracted Products: 4 records
[2026-11-25 21:48:17 UTC]   Extracted Accounts: 2383 records
[2026-11-25 21:48:17 UTC]   Extracted Forms: 24 records
[2026-11-25 21:48:17 UTC]   Extracted Training_Plans: 168 records
[2026-11-25 21:48:17 UTC]   Transformed PH: applicants=780 graduates=618
[2026-11-25 21:48:17 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-25 21:48:17 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-25 21:48:17 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-25 21:48:17 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-25 21:48:17 UTC]   dashboard_data.json written (2253.1 KB)
[2026-11-25 21:48:17 UTC]   dashboard_data.json synced to portal/data/
[2026-11-25 21:48:17 UTC] Pipeline complete in 39s
[2026-11-25 21:49:52 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-25 21:50:32 UTC]   Extracted Deals: 4511 records
[2026-11-25 21:50:32 UTC]   Extracted Solutions: 136 records
[2026-11-25 21:50:32 UTC]   Extracted Products: 4 records
[2026-11-25 21:50:32 UTC]   Extracted Accounts: 2383 records
[2026-11-25 21:50:32 UTC]   Extracted Forms: 24 records
[2026-11-25 21:50:32 UTC]   Extracted Training_Plans: 168 records
[2026-11-25 21:50:32 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-25 21:50:32 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-25 21:50:32 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-25 21:50:32 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-25 21:50:32 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-25 21:50:32 UTC]   dashboard_data.json written (2253.1 KB)
[2026-11-25 21:50:32 UTC]   dashboard_data.json synced to portal/data/
[2026-11-25 21:50:32 UTC] Pipeline complete in 39s
[2026-11-26 06:33:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-26 06:33:53 UTC]   Extracted Deals: 4511 records
[2026-11-26 06:33:53 UTC]   Extracted Solutions: 136 records
[2026-11-26 06:33:53 UTC]   Extracted Products: 4 records
[2026-11-26 06:33:53 UTC]   Extracted Accounts: 2383 records
[2026-11-26 06:33:53 UTC]   Extracted Forms: 24 records
[2026-11-26 06:33:53 UTC]   Extracted Training_Plans: 168 records
[2026-11-26 06:33:53 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-26 06:33:53 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-26 06:33:53 UTC]   Transformed KR: applicants=225 graduates=184
[2026-11-26 06:33:53 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-26 06:33:53 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-26 06:33:53 UTC]   dashboard_data.json written (2253.1 KB)
[2026-11-26 06:33:53 UTC]   dashboard_data.json synced to portal/data/
[2026-11-26 06:33:53 UTC] Pipeline complete in 43s
[2026-11-27 06:23:21 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-27 06:24:07 UTC]   Extracted Deals: 4512 records
[2026-11-27 06:24:07 UTC]   Extracted Solutions: 136 records
[2026-11-27 06:24:07 UTC]   Extracted Products: 4 records
[2026-11-27 06:24:07 UTC]   Extracted Accounts: 2383 records
[2026-11-27 06:24:07 UTC]   Extracted Forms: 24 records
[2026-11-27 06:24:07 UTC]   Extracted Training_Plans: 168 records
[2026-11-27 06:24:07 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-27 06:24:07 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-27 06:24:07 UTC]   Transformed KR: applicants=226 graduates=185
[2026-11-27 06:24:07 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-27 06:24:07 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-27 06:24:07 UTC]   dashboard_data.json written (2254.3 KB)
[2026-11-27 06:24:07 UTC]   dashboard_data.json synced to portal/data/
[2026-11-27 06:24:07 UTC] Pipeline complete in 46s
[2026-11-28 05:59:45 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-28 06:00:31 UTC]   Extracted Deals: 4512 records
[2026-11-28 06:00:31 UTC]   Extracted Solutions: 136 records
[2026-11-28 06:00:31 UTC]   Extracted Products: 4 records
[2026-11-28 06:00:31 UTC]   Extracted Accounts: 2383 records
[2026-11-28 06:00:31 UTC]   Extracted Forms: 24 records
[2026-11-28 06:00:31 UTC]   Extracted Training_Plans: 168 records
[2026-11-28 06:00:32 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-28 06:00:32 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-28 06:00:32 UTC]   Transformed KR: applicants=226 graduates=185
[2026-11-28 06:00:32 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-28 06:00:32 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-28 06:00:32 UTC]   dashboard_data.json written (2254.3 KB)
[2026-11-28 06:00:32 UTC]   dashboard_data.json synced to portal/data/
[2026-11-28 06:00:32 UTC] Pipeline complete in 46s
[2026-11-29 05:15:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-29 05:15:51 UTC]   Extracted Deals: 4512 records
[2026-11-29 05:15:51 UTC]   Extracted Solutions: 136 records
[2026-11-29 05:15:51 UTC]   Extracted Products: 4 records
[2026-11-29 05:15:51 UTC]   Extracted Accounts: 2383 records
[2026-11-29 05:15:51 UTC]   Extracted Forms: 24 records
[2026-11-29 05:15:51 UTC]   Extracted Training_Plans: 168 records
[2026-11-29 05:15:51 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-29 05:15:51 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-29 05:15:51 UTC]   Transformed KR: applicants=226 graduates=185
[2026-11-29 05:15:51 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-29 05:15:51 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-29 05:15:51 UTC]   dashboard_data.json written (2254.3 KB)
[2026-11-29 05:15:51 UTC]   dashboard_data.json synced to portal/data/
[2026-11-29 05:15:51 UTC] Pipeline complete in 41s
[2026-11-30 05:51:33 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-11-30 05:52:17 UTC]   Extracted Deals: 4512 records
[2026-11-30 05:52:17 UTC]   Extracted Solutions: 136 records
[2026-11-30 05:52:17 UTC]   Extracted Products: 4 records
[2026-11-30 05:52:17 UTC]   Extracted Accounts: 2383 records
[2026-11-30 05:52:17 UTC]   Extracted Forms: 24 records
[2026-11-30 05:52:17 UTC]   Extracted Training_Plans: 168 records
[2026-11-30 05:52:17 UTC]   Transformed PH: applicants=780 graduates=634
[2026-11-30 05:52:17 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-11-30 05:52:17 UTC]   Transformed KR: applicants=226 graduates=185
[2026-11-30 05:52:17 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-11-30 05:52:17 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-11-30 05:52:17 UTC]   dashboard_data.json written (2254.6 KB)
[2026-11-30 05:52:17 UTC]   dashboard_data.json synced to portal/data/
[2026-11-30 05:52:17 UTC] Pipeline complete in 43s
[2026-12-01 13:55:36 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-01 13:56:18 UTC]   Extracted Deals: 4512 records
[2026-12-01 13:56:18 UTC]   Extracted Solutions: 136 records
[2026-12-01 13:56:18 UTC]   Extracted Products: 4 records
[2026-12-01 13:56:18 UTC]   Extracted Accounts: 2383 records
[2026-12-01 13:56:18 UTC]   Extracted Forms: 24 records
[2026-12-01 13:56:18 UTC]   Extracted Training_Plans: 168 records
[2026-12-01 13:56:18 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-01 13:56:18 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-01 13:56:18 UTC]   Transformed KR: applicants=226 graduates=185
[2026-12-01 13:56:18 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-01 13:56:18 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-01 13:56:18 UTC]   dashboard_data.json written (2254.6 KB)
[2026-12-01 13:56:18 UTC]   dashboard_data.json synced to portal/data/
[2026-12-01 13:56:18 UTC] Pipeline complete in 42s
[2026-12-02 19:50:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-02 19:50:48 UTC]   Extracted Deals: 4512 records
[2026-12-02 19:50:48 UTC]   Extracted Solutions: 136 records
[2026-12-02 19:50:48 UTC]   Extracted Products: 4 records
[2026-12-02 19:50:48 UTC]   Extracted Accounts: 2383 records
[2026-12-02 19:50:48 UTC]   Extracted Forms: 24 records
[2026-12-02 19:50:48 UTC]   Extracted Training_Plans: 168 records
[2026-12-02 19:50:48 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-02 19:50:48 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-02 19:50:48 UTC]   Transformed KR: applicants=226 graduates=185
[2026-12-02 19:50:48 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-02 19:50:48 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-02 19:50:48 UTC]   dashboard_data.json written (2254.6 KB)
[2026-12-02 19:50:48 UTC]   dashboard_data.json synced to portal/data/
[2026-12-02 19:50:48 UTC] Pipeline complete in 39s
[2026-12-03 23:24:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-03 23:25:34 UTC]   Extracted Deals: 4512 records
[2026-12-03 23:25:34 UTC]   Extracted Solutions: 136 records
[2026-12-03 23:25:34 UTC]   Extracted Products: 4 records
[2026-12-03 23:25:34 UTC]   Extracted Accounts: 2383 records
[2026-12-03 23:25:34 UTC]   Extracted Forms: 24 records
[2026-12-03 23:25:34 UTC]   Extracted Training_Plans: 168 records
[2026-12-03 23:25:34 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-03 23:25:34 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-03 23:25:34 UTC]   Transformed KR: applicants=226 graduates=185
[2026-12-03 23:25:34 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-03 23:25:34 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-03 23:25:34 UTC]   dashboard_data.json written (2254.6 KB)
[2026-12-03 23:25:34 UTC]   dashboard_data.json synced to portal/data/
[2026-12-03 23:25:34 UTC] Pipeline complete in 42s
[2026-12-04 12:39:43 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-04 12:40:26 UTC]   Extracted Deals: 4513 records
[2026-12-04 12:40:26 UTC]   Extracted Solutions: 136 records
[2026-12-04 12:40:26 UTC]   Extracted Products: 4 records
[2026-12-04 12:40:26 UTC]   Extracted Accounts: 2383 records
[2026-12-04 12:40:26 UTC]   Extracted Forms: 24 records
[2026-12-04 12:40:26 UTC]   Extracted Training_Plans: 168 records
[2026-12-04 12:40:26 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-04 12:40:26 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-04 12:40:26 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-04 12:40:26 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-04 12:40:26 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-04 12:40:26 UTC]   dashboard_data.json written (2298.8 KB)
[2026-12-04 12:40:26 UTC]   dashboard_data.json synced to portal/data/
[2026-12-04 12:40:26 UTC] Pipeline complete in 42s
[2026-12-05 05:46:33 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-05 05:47:13 UTC]   Extracted Deals: 4513 records
[2026-12-05 05:47:13 UTC]   Extracted Solutions: 136 records
[2026-12-05 05:47:13 UTC]   Extracted Products: 4 records
[2026-12-05 05:47:13 UTC]   Extracted Accounts: 2383 records
[2026-12-05 05:47:13 UTC]   Extracted Forms: 24 records
[2026-12-05 05:47:13 UTC]   Extracted Training_Plans: 168 records
[2026-12-05 05:47:13 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-05 05:47:13 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-05 05:47:13 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-05 05:47:13 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-05 05:47:13 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-05 05:47:13 UTC]   dashboard_data.json written (2298.6 KB)
[2026-12-05 05:47:13 UTC]   dashboard_data.json synced to portal/data/
[2026-12-05 05:47:13 UTC] Pipeline complete in 40s
[2026-12-06 05:30:25 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-06 05:31:05 UTC]   Extracted Deals: 4513 records
[2026-12-06 05:31:05 UTC]   Extracted Solutions: 136 records
[2026-12-06 05:31:05 UTC]   Extracted Products: 4 records
[2026-12-06 05:31:05 UTC]   Extracted Accounts: 2383 records
[2026-12-06 05:31:05 UTC]   Extracted Forms: 24 records
[2026-12-06 05:31:05 UTC]   Extracted Training_Plans: 168 records
[2026-12-06 05:31:05 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-06 05:31:05 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-06 05:31:05 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-06 05:31:05 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-06 05:31:05 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-06 05:31:06 UTC]   dashboard_data.json written (2298.6 KB)
[2026-12-06 05:31:06 UTC]   dashboard_data.json synced to portal/data/
[2026-12-06 05:31:06 UTC] Pipeline complete in 40s
[2026-12-07 05:53:14 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-07 05:53:58 UTC]   Extracted Deals: 4513 records
[2026-12-07 05:53:58 UTC]   Extracted Solutions: 136 records
[2026-12-07 05:53:58 UTC]   Extracted Products: 4 records
[2026-12-07 05:53:58 UTC]   Extracted Accounts: 2383 records
[2026-12-07 05:53:58 UTC]   Extracted Forms: 24 records
[2026-12-07 05:53:58 UTC]   Extracted Training_Plans: 168 records
[2026-12-07 05:53:58 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-07 05:53:58 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-07 05:53:58 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-07 05:53:58 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-07 05:53:58 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-07 05:53:58 UTC]   dashboard_data.json written (2298.6 KB)
[2026-12-07 05:53:58 UTC]   dashboard_data.json synced to portal/data/
[2026-12-07 05:53:58 UTC] Pipeline complete in 44s
[2026-12-08 09:34:18 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-08 09:35:06 UTC]   Extracted Deals: 4513 records
[2026-12-08 09:35:06 UTC]   Extracted Solutions: 136 records
[2026-12-08 09:35:06 UTC]   Extracted Products: 4 records
[2026-12-08 09:35:06 UTC]   Extracted Accounts: 2383 records
[2026-12-08 09:35:06 UTC]   Extracted Forms: 24 records
[2026-12-08 09:35:06 UTC]   Extracted Training_Plans: 168 records
[2026-12-08 09:35:06 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-08 09:35:06 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-08 09:35:06 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-08 09:35:06 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-08 09:35:06 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-08 09:35:06 UTC]   dashboard_data.json written (2298.6 KB)
[2026-12-08 09:35:06 UTC]   dashboard_data.json synced to portal/data/
[2026-12-08 09:35:06 UTC] Pipeline complete in 48s
[2026-12-09 09:14:35 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-09 09:15:20 UTC]   Extracted Deals: 4513 records
[2026-12-09 09:15:20 UTC]   Extracted Solutions: 137 records
[2026-12-09 09:15:20 UTC]   Extracted Products: 4 records
[2026-12-09 09:15:20 UTC]   Extracted Accounts: 2383 records
[2026-12-09 09:15:20 UTC]   Extracted Forms: 24 records
[2026-12-09 09:15:20 UTC]   Extracted Training_Plans: 168 records
[2026-12-09 09:15:20 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-09 09:15:20 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-09 09:15:20 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-09 09:15:20 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-09 09:15:20 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-09 09:15:20 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-09 09:15:20 UTC]   dashboard_data.json synced to portal/data/
[2026-12-09 09:15:20 UTC] Pipeline complete in 45s
[2026-12-10 12:40:39 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-10 12:41:23 UTC]   Extracted Deals: 4513 records
[2026-12-10 12:41:23 UTC]   Extracted Solutions: 137 records
[2026-12-10 12:41:23 UTC]   Extracted Products: 4 records
[2026-12-10 12:41:23 UTC]   Extracted Accounts: 2383 records
[2026-12-10 12:41:23 UTC]   Extracted Forms: 24 records
[2026-12-10 12:41:23 UTC]   Extracted Training_Plans: 168 records
[2026-12-10 12:41:23 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-10 12:41:23 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-10 12:41:23 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-10 12:41:23 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-10 12:41:23 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-10 12:41:23 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-10 12:41:23 UTC]   dashboard_data.json synced to portal/data/
[2026-12-10 12:41:23 UTC] Pipeline complete in 44s
[2026-12-11 13:22:10 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-11 13:22:54 UTC]   Extracted Deals: 4513 records
[2026-12-11 13:22:54 UTC]   Extracted Solutions: 137 records
[2026-12-11 13:22:54 UTC]   Extracted Products: 4 records
[2026-12-11 13:22:54 UTC]   Extracted Accounts: 2383 records
[2026-12-11 13:22:54 UTC]   Extracted Forms: 24 records
[2026-12-11 13:22:54 UTC]   Extracted Training_Plans: 168 records
[2026-12-11 13:22:54 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-11 13:22:54 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-11 13:22:54 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-11 13:22:54 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-11 13:22:54 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-11 13:22:54 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-11 13:22:54 UTC]   dashboard_data.json synced to portal/data/
[2026-12-11 13:22:54 UTC] Pipeline complete in 43s
[2026-12-12 13:27:10 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-12 13:27:53 UTC]   Extracted Deals: 4513 records
[2026-12-12 13:27:53 UTC]   Extracted Solutions: 137 records
[2026-12-12 13:27:53 UTC]   Extracted Products: 4 records
[2026-12-12 13:27:53 UTC]   Extracted Accounts: 2383 records
[2026-12-12 13:27:53 UTC]   Extracted Forms: 24 records
[2026-12-12 13:27:53 UTC]   Extracted Training_Plans: 168 records
[2026-12-12 13:27:54 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-12 13:27:54 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-12 13:27:54 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-12 13:27:54 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-12 13:27:54 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-12 13:27:54 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-12 13:27:54 UTC]   dashboard_data.json synced to portal/data/
[2026-12-12 13:27:54 UTC] Pipeline complete in 43s
[2026-12-13 11:22:39 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-13 11:23:20 UTC]   Extracted Deals: 4513 records
[2026-12-13 11:23:20 UTC]   Extracted Solutions: 137 records
[2026-12-13 11:23:20 UTC]   Extracted Products: 4 records
[2026-12-13 11:23:20 UTC]   Extracted Accounts: 2383 records
[2026-12-13 11:23:20 UTC]   Extracted Forms: 24 records
[2026-12-13 11:23:20 UTC]   Extracted Training_Plans: 168 records
[2026-12-13 11:23:20 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-13 11:23:20 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-13 11:23:20 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-13 11:23:20 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-13 11:23:20 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-13 11:23:20 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-13 11:23:20 UTC]   dashboard_data.json synced to portal/data/
[2026-12-13 11:23:20 UTC] Pipeline complete in 40s
[2026-12-14 12:06:28 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-14 12:07:15 UTC]   Extracted Deals: 4513 records
[2026-12-14 12:07:15 UTC]   Extracted Solutions: 137 records
[2026-12-14 12:07:15 UTC]   Extracted Products: 4 records
[2026-12-14 12:07:15 UTC]   Extracted Accounts: 2383 records
[2026-12-14 12:07:15 UTC]   Extracted Forms: 24 records
[2026-12-14 12:07:15 UTC]   Extracted Training_Plans: 168 records
[2026-12-14 12:07:15 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-14 12:07:15 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-14 12:07:15 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-14 12:07:15 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-14 12:07:15 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-14 12:07:15 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-14 12:07:15 UTC]   dashboard_data.json synced to portal/data/
[2026-12-14 12:07:15 UTC] Pipeline complete in 46s
[2026-12-15 18:00:33 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-15 18:01:16 UTC]   Extracted Deals: 4513 records
[2026-12-15 18:01:16 UTC]   Extracted Solutions: 137 records
[2026-12-15 18:01:16 UTC]   Extracted Products: 4 records
[2026-12-15 18:01:16 UTC]   Extracted Accounts: 2383 records
[2026-12-15 18:01:16 UTC]   Extracted Forms: 24 records
[2026-12-15 18:01:16 UTC]   Extracted Training_Plans: 168 records
[2026-12-15 18:01:16 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-15 18:01:16 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-15 18:01:16 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-15 18:01:16 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-15 18:01:16 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-15 18:01:16 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-15 18:01:16 UTC]   dashboard_data.json synced to portal/data/
[2026-12-15 18:01:16 UTC] Pipeline complete in 42s
[2026-12-16 00:53:09 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 00:53:56 UTC]   Extracted Deals: 4513 records
[2026-12-16 00:53:56 UTC]   Extracted Solutions: 137 records
[2026-12-16 00:53:56 UTC]   Extracted Products: 4 records
[2026-12-16 00:53:56 UTC]   Extracted Accounts: 2383 records
[2026-12-16 00:53:56 UTC]   Extracted Forms: 24 records
[2026-12-16 00:53:56 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 00:53:57 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 00:53:57 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 00:53:57 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 00:53:57 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 00:53:57 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 00:53:57 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-16 00:53:57 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 00:53:57 UTC] Pipeline complete in 47s
[2026-12-16 00:58:32 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 00:59:12 UTC]   Extracted Deals: 4513 records
[2026-12-16 00:59:12 UTC]   Extracted Solutions: 137 records
[2026-12-16 00:59:12 UTC]   Extracted Products: 4 records
[2026-12-16 00:59:12 UTC]   Extracted Accounts: 2383 records
[2026-12-16 00:59:12 UTC]   Extracted Forms: 24 records
[2026-12-16 00:59:12 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 00:59:12 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 00:59:12 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 00:59:12 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 00:59:12 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 00:59:12 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 00:59:12 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-16 00:59:12 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 00:59:12 UTC] Pipeline complete in 39s
[2026-12-16 01:10:15 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 01:10:57 UTC]   Extracted Deals: 4513 records
[2026-12-16 01:10:57 UTC]   Extracted Solutions: 137 records
[2026-12-16 01:10:57 UTC]   Extracted Products: 4 records
[2026-12-16 01:10:57 UTC]   Extracted Accounts: 2383 records
[2026-12-16 01:10:57 UTC]   Extracted Forms: 24 records
[2026-12-16 01:10:57 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 01:10:57 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 01:10:57 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 01:10:57 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 01:10:57 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 01:10:57 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 01:10:57 UTC]   dashboard_data.json written (2299.6 KB)
[2026-12-16 01:10:57 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 01:10:57 UTC] Pipeline complete in 42s
[2026-12-16 01:25:03 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 01:25:43 UTC]   Extracted Deals: 4513 records
[2026-12-16 01:25:43 UTC]   Extracted Solutions: 137 records
[2026-12-16 01:25:43 UTC]   Extracted Products: 4 records
[2026-12-16 01:25:43 UTC]   Extracted Accounts: 2383 records
[2026-12-16 01:25:43 UTC]   Extracted Forms: 24 records
[2026-12-16 01:25:43 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 01:25:44 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 01:25:44 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 01:25:44 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 01:25:44 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 01:25:44 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 01:25:44 UTC]   dashboard_data.json written (2299.2 KB)
[2026-12-16 01:25:44 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 01:25:44 UTC] Pipeline complete in 40s
[2026-12-16 02:11:56 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 02:12:38 UTC]   Extracted Deals: 4513 records
[2026-12-16 02:12:38 UTC]   Extracted Solutions: 137 records
[2026-12-16 02:12:38 UTC]   Extracted Products: 4 records
[2026-12-16 02:12:38 UTC]   Extracted Accounts: 2383 records
[2026-12-16 02:12:38 UTC]   Extracted Forms: 24 records
[2026-12-16 02:12:38 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 02:12:39 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 02:12:39 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 02:12:39 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 02:12:39 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 02:12:39 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 02:12:39 UTC]   dashboard_data.json written (2299.2 KB)
[2026-12-16 02:12:39 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 02:12:39 UTC] Pipeline complete in 42s
[2026-12-16 10:52:17 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-16 10:53:02 UTC]   Extracted Deals: 4513 records
[2026-12-16 10:53:02 UTC]   Extracted Solutions: 137 records
[2026-12-16 10:53:02 UTC]   Extracted Products: 4 records
[2026-12-16 10:53:02 UTC]   Extracted Accounts: 2383 records
[2026-12-16 10:53:02 UTC]   Extracted Forms: 24 records
[2026-12-16 10:53:02 UTC]   Extracted Training_Plans: 168 records
[2026-12-16 10:53:02 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-16 10:53:02 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-16 10:53:02 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-16 10:53:02 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-16 10:53:02 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-16 10:53:02 UTC]   dashboard_data.json written (2299.2 KB)
[2026-12-16 10:53:02 UTC]   dashboard_data.json synced to portal/data/
[2026-12-16 10:53:02 UTC] Pipeline complete in 45s
[2026-12-17 04:25:44 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-17 04:26:28 UTC]   Extracted Deals: 4513 records
[2026-12-17 04:26:28 UTC]   Extracted Solutions: 137 records
[2026-12-17 04:26:28 UTC]   Extracted Products: 4 records
[2026-12-17 04:26:28 UTC]   Extracted Accounts: 2383 records
[2026-12-17 04:26:28 UTC]   Extracted Forms: 24 records
[2026-12-17 04:26:28 UTC]   Extracted Training_Plans: 168 records
[2026-12-17 04:26:28 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-17 04:26:28 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-17 04:26:28 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-17 04:26:28 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-17 04:26:28 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-17 04:26:28 UTC]   dashboard_data.json written (2299.4 KB)
[2026-12-17 04:26:28 UTC]   dashboard_data.json synced to portal/data/
[2026-12-17 04:26:28 UTC] Pipeline complete in 44s
[2026-12-18 03:43:45 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-18 03:44:30 UTC]   Extracted Deals: 4513 records
[2026-12-18 03:44:30 UTC]   Extracted Solutions: 137 records
[2026-12-18 03:44:30 UTC]   Extracted Products: 4 records
[2026-12-18 03:44:30 UTC]   Extracted Accounts: 2383 records
[2026-12-18 03:44:30 UTC]   Extracted Forms: 24 records
[2026-12-18 03:44:30 UTC]   Extracted Training_Plans: 168 records
[2026-12-18 03:44:30 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-18 03:44:30 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-18 03:44:30 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-18 03:44:30 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-18 03:44:30 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-18 03:44:30 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-18 03:44:30 UTC]   dashboard_data.json synced to portal/data/
[2026-12-18 03:44:30 UTC] Pipeline complete in 45s
[2026-12-19 03:39:33 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-19 03:40:14 UTC]   Extracted Deals: 4513 records
[2026-12-19 03:40:14 UTC]   Extracted Solutions: 137 records
[2026-12-19 03:40:14 UTC]   Extracted Products: 4 records
[2026-12-19 03:40:14 UTC]   Extracted Accounts: 2383 records
[2026-12-19 03:40:14 UTC]   Extracted Forms: 24 records
[2026-12-19 03:40:14 UTC]   Extracted Training_Plans: 168 records
[2026-12-19 03:40:14 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-19 03:40:14 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-19 03:40:14 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-19 03:40:14 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-19 03:40:14 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-19 03:40:14 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-19 03:40:14 UTC]   dashboard_data.json synced to portal/data/
[2026-12-19 03:40:14 UTC] Pipeline complete in 40s
[2026-12-20 03:23:46 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-20 03:24:28 UTC]   Extracted Deals: 4513 records
[2026-12-20 03:24:28 UTC]   Extracted Solutions: 137 records
[2026-12-20 03:24:28 UTC]   Extracted Products: 4 records
[2026-12-20 03:24:28 UTC]   Extracted Accounts: 2383 records
[2026-12-20 03:24:28 UTC]   Extracted Forms: 24 records
[2026-12-20 03:24:28 UTC]   Extracted Training_Plans: 168 records
[2026-12-20 03:24:28 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-20 03:24:28 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-20 03:24:28 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-20 03:24:28 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-20 03:24:28 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-20 03:24:28 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-20 03:24:28 UTC]   dashboard_data.json synced to portal/data/
[2026-12-20 03:24:28 UTC] Pipeline complete in 41s
[2026-12-21 03:44:10 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-21 03:44:51 UTC]   Extracted Deals: 4513 records
[2026-12-21 03:44:51 UTC]   Extracted Solutions: 137 records
[2026-12-21 03:44:51 UTC]   Extracted Products: 4 records
[2026-12-21 03:44:51 UTC]   Extracted Accounts: 2383 records
[2026-12-21 03:44:51 UTC]   Extracted Forms: 24 records
[2026-12-21 03:44:51 UTC]   Extracted Training_Plans: 168 records
[2026-12-21 03:44:51 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-21 03:44:51 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-21 03:44:51 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-21 03:44:51 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-21 03:44:51 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-21 03:44:51 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-21 03:44:51 UTC]   dashboard_data.json synced to portal/data/
[2026-12-21 03:44:51 UTC] Pipeline complete in 41s
[2026-12-22 05:17:51 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-22 05:18:34 UTC]   Extracted Deals: 4513 records
[2026-12-22 05:18:34 UTC]   Extracted Solutions: 137 records
[2026-12-22 05:18:34 UTC]   Extracted Products: 4 records
[2026-12-22 05:18:34 UTC]   Extracted Accounts: 2383 records
[2026-12-22 05:18:34 UTC]   Extracted Forms: 24 records
[2026-12-22 05:18:34 UTC]   Extracted Training_Plans: 168 records
[2026-12-22 05:18:34 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-22 05:18:34 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-22 05:18:34 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-22 05:18:34 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-22 05:18:34 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-22 05:18:34 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-22 05:18:34 UTC]   dashboard_data.json synced to portal/data/
[2026-12-22 05:18:34 UTC] Pipeline complete in 43s
[2026-12-23 04:34:19 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-23 04:34:58 UTC]   Extracted Deals: 4513 records
[2026-12-23 04:34:58 UTC]   Extracted Solutions: 137 records
[2026-12-23 04:34:58 UTC]   Extracted Products: 4 records
[2026-12-23 04:34:58 UTC]   Extracted Accounts: 2383 records
[2026-12-23 04:34:58 UTC]   Extracted Forms: 24 records
[2026-12-23 04:34:58 UTC]   Extracted Training_Plans: 168 records
[2026-12-23 04:34:59 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-23 04:34:59 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-23 04:34:59 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-23 04:34:59 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-23 04:34:59 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-23 04:34:59 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-23 04:34:59 UTC]   dashboard_data.json synced to portal/data/
[2026-12-23 04:34:59 UTC] Pipeline complete in 40s
[2026-12-24 04:40:32 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-24 04:41:12 UTC]   Extracted Deals: 4513 records
[2026-12-24 04:41:12 UTC]   Extracted Solutions: 137 records
[2026-12-24 04:41:12 UTC]   Extracted Products: 4 records
[2026-12-24 04:41:12 UTC]   Extracted Accounts: 2383 records
[2026-12-24 04:41:12 UTC]   Extracted Forms: 24 records
[2026-12-24 04:41:12 UTC]   Extracted Training_Plans: 168 records
[2026-12-24 04:41:12 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-24 04:41:12 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-24 04:41:12 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-24 04:41:12 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-24 04:41:12 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-24 04:41:12 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-24 04:41:12 UTC]   dashboard_data.json synced to portal/data/
[2026-12-24 04:41:12 UTC] Pipeline complete in 40s
[2026-12-25 04:22:12 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-25 04:22:58 UTC]   Extracted Deals: 4513 records
[2026-12-25 04:22:58 UTC]   Extracted Solutions: 137 records
[2026-12-25 04:22:58 UTC]   Extracted Products: 4 records
[2026-12-25 04:22:58 UTC]   Extracted Accounts: 2383 records
[2026-12-25 04:22:58 UTC]   Extracted Forms: 24 records
[2026-12-25 04:22:58 UTC]   Extracted Training_Plans: 168 records
[2026-12-25 04:22:58 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-25 04:22:58 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-25 04:22:58 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-25 04:22:58 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-25 04:22:58 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-25 04:22:58 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-25 04:22:58 UTC]   dashboard_data.json synced to portal/data/
[2026-12-25 04:22:58 UTC] Pipeline complete in 46s
[2026-12-26 04:20:08 UTC] Pipeline started. portal=ALL skip_extract=False
[2026-12-26 04:20:52 UTC]   Extracted Deals: 4513 records
[2026-12-26 04:20:52 UTC]   Extracted Solutions: 137 records
[2026-12-26 04:20:52 UTC]   Extracted Products: 4 records
[2026-12-26 04:20:52 UTC]   Extracted Accounts: 2383 records
[2026-12-26 04:20:52 UTC]   Extracted Forms: 24 records
[2026-12-26 04:20:52 UTC]   Extracted Training_Plans: 168 records
[2026-12-26 04:20:52 UTC]   Transformed PH: applicants=780 graduates=634
[2026-12-26 04:20:52 UTC]   Transformed PK: applicants=1097 graduates=338
[2026-12-26 04:20:52 UTC]   Transformed KR: applicants=227 graduates=201
[2026-12-26 04:20:52 UTC]   Transformed ID: applicants=1776 graduates=794
[2026-12-26 04:20:52 UTC]   Transformed backbone: applicants=614 graduates=265
[2026-12-26 04:20:52 UTC]   dashboard_data.json written (2299.1 KB)
[2026-12-26 04:20:52 UTC]   dashboard_data.json synced to portal/data/
[2026-12-26 04:20:52 UTC] Pipeline complete in 44s
