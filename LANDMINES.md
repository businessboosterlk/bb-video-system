# bb-video-system — LANDMINES

Permanent register of defects found in this system, their root cause, and the
block that stops them coming back. Prefix `L-VID-`.

System: `~/bb-video-system/index.html` (single file, 4,529 lines)
Live: https://businessboosterlk.github.io/bb-video-system/
Supabase: yyviiwnqgphyklcoijyd (Tokyo) · accent `#a855f7`

This system hosts the **BB Sentinel watchdog** (index.html line 4057 onward), the
cross-system error log that writes to `system_bug_log` for all five systems.
Breaking the Sentinel blinds every other system. Treat that block as load-bearing.

---

## L-VID-001 — the boot query pulls 9.6 MB of base64 images on every load

**Status:** FIXED 2026-08-10. Measured in a browser: **12,344,682 bytes down to
36,300**, a 340x reduction, 99.71 per cent. Per open tab per hour: 235 MB to 0.7 MB.
It had grown from 10.1 MB to 11.8 MB during the single day it took to fix, because
people kept attaching images, which is the whole argument for compressing on upload.

The fix: no list query selects `image_url`; a 215-byte companion query says which
rows carry one; images load only when they scroll on screen and cache for the
session; uploads are downscaled to 1400px JPEG q0.82 before storage; inserts ask
for `id` back so the response cannot echo the base64.

**Observed, measured against the live database on 2026-07-30:**

| Query | Bytes on the wire | Rows |
|---|---|---|
| `video_project_comments?select=*` (what runs today, line 1165) | **10,102,697** | 169 |
| `select=id,video_project_id,body,author,created_at,is_done` | 30,687 | 169 |
| `select=id&image_url=not.is.null` (companion) | 215 | 16 |

9,833 kB of that payload is base64 text in `image_url`, from **16 images across
169 comments**. The largest single image is 1,691 kB. Every other table loaded at
boot totals roughly 178 kB combined.

So **97.5 per cent of the boot payload is 16 images**, and the row count is
identical either way. Nothing is lost by excluding the column.

**Root cause.** Three compounding faults, the same shape as the confirmed Graphic
System defect in `bb-base64-image-perf-landmine`:

1. `fetchAll()` line 1165 does `select('*')` on `video_project_comments` with no
   limit and no date filter. Line 1161 does the same on `video_chat_messages`
   (0 rows today, so latent, not yet biting).
2. `readImageFile()` line ~907 does a raw `FileReader.readAsDataURL` with **no
   compression at all**, capped only at 3 MB per file. Base64 inflates by about a
   third, so a 3 MB upload lands as roughly 4 MB of text in Postgres.
3. Line 1090 re-runs the whole of `fetchAll` on a timer, `REFRESH_MS = 180000`
   (3 minutes). That is ~20 boot payloads an hour, so **roughly 197 MB per open
   tab per hour** at today's data size.

**The tell that this was already hurting.** The comment on line 686 reads
`// 3 min (was 20s — that burned the DB bandwidth quota)`. The bandwidth quota was
already blown once. The fix applied then slowed the poll, which treated the
symptom. The 10 MB payload behind it was never touched, and it grows with every
image anyone attaches.

**Why it is not just a bandwidth bill.** `image_url` is genuinely rendered, but
only on the Team Chat page (line 2886), and only for **one client at a time**. The
app downloads every image belonging to every client to render a page the user may
never open.

**The permanent block:**
- Never `select('*')` on `video_project_comments` or `video_chat_messages`. List
  queries name their columns explicitly and omit `image_url`.
- Fetch images on demand for the rows actually on screen, never up front.
- Compress on upload before the data URI is ever built: canvas downscale to max
  1400px, JPEG q0.82. The proven Graphic System numbers were 9.3 MB down to 86 kB.
- Any new `select('*')` added to this file must be checked against the column list
  of the table it hits. Sixteen `select('*')` calls exist; the ones that matter are
  the ones touching a table with an image column.

**Tables in this system that hold base64 today:** `video_project_comments.image_url`
and `video_chat_messages.image_url`. `video_inspo.thumbnail` is a typed URL, not
base64 (0 rows, verified). No other table in this system has an image column.

**Not fixed by this entry:** the 16 existing oversized images are live client data
and stay untouched until Thulaib says otherwise. The long-term fix is a Supabase
Storage bucket, which is an infrastructure change needing approval.

---

## L-VID-003 — four screens, four different opinions about "which month"

**Status:** FIXED in the working copy 2026-08-10, awaiting Thulaib's go to deploy.

**Reported by Thulaib:** move a video to Add to Drive, the Pipeline counts it,
the Clients page for that month still reads zero.

**Observed, measured against live data.** BS WITH LEON, May 2026:

| Rule | Where it lived | Reported |
|---|---|---|
| Tagged month, live projects only | Pipeline summary, line 1536 + 1566 | 4 |
| Tagged month, archived included | Quarterly plan, line 2524 | 15 |
| Calendar month the editor finished in | **Clients page, line 2431** | **0** |
| Every add_to_drive ever, no month at all | Client drill-in, line 2719 | all |

**Root cause.** The four May videos are tagged `target_month=5` but carry
`completed_at = 2026-06-24`. The Clients page asked "what was finished between
1 May and 31 May", got nothing, and printed 0. Any video delivered even one day
late lands in the wrong month, so this broke every month for every client. The
pristine file reported **0 videos delivered in May across all 23 clients**.

Two faults rode along in the same code:
- `videoTarget()` always read the **current** month, so picking May moved the
  numerator and left the denominator on today's month.
- The Pipeline month filter matched `target_month` and ignored `target_year`, so
  May 2026 silently merged with May of any other year.

**The permanent block.** One rule, one function, installed just below
`COMPLETED_STAGES`:
- `inTargetMonth(p,year,month)` decides which month a video belongs to.
- `monthDelivery(clientId,year,month)` is the ONLY way to answer "how many did
  we deliver". Every surface calls it. Never re-implement the filter inline.
- A video belongs to the month it was **tagged** for, never the date it was
  finished.
- **Archived videos count.** Archiving clears the board, it does not undo a
  delivery, and a month's number must not move because someone tidied up.
- Month pickers carry the year (`YYYY-MM`) on both screens, so a month can never
  be matched without its year.

**Verified:** 8 assertions against live rows, both screens now agree at 15 for
Leon May, the live-only subset still equals the 4 cards on the board, May 2025
stays isolated from May 2026, and the target follows the selected month.

**This fix exposes a data problem it does not solve.** Counting honestly makes
three clients read over contract for May: BS WITH LEON 15/8, LGL 14/6, GUIDING
STEPS COLLEGE 5/4. That is the data, not the arithmetic. Across the table:
- **35** duplicate title groups (APR VID 1 exists twice, APR VID 10 twice, more)
- **42** projects whose title month disagrees with the tagged month, 27 of them
  titled "APR VID..." but tagged May
- **5** projects with no month tagged at all
- **25** archived projects still sitting on the retired `sent_to_client` stage,
  which no rule counts as delivered

Rather than hide it, the fix flags it: an over-contract row shows an "over" chip
explaining the likely cause, and the Pipeline summary prints a line naming how
many clients are above contract. **No data has been changed.** The cleanup list
is Thulaib's to review.

---

## L-VID-004 — "In editing now" counted 48 videos nobody was editing

**Status:** FIXED 2026-08-10, same ship as L-VID-003.

**Observed.** The Weekly Plan master summary showed "In editing now: 53". The code
(line 3139) counted every live project whose stage was not `add_to_drive`. The
real breakdown of those 53:

| Stage | Count | Who is actually holding it |
|---|---|---|
| client_review | 24 | the client |
| video_head_review | 10 | Ushane |
| team_review | 8 | the team |
| client_changes | 6 | the client |
| changes | 2 | an editor |
| **editing** | **2** | **an editor** |
| video_shot | 1 | nobody yet |

So **2 of 53** were at the Editing stage and 48 were parked with reviewers or
clients. A head of department reading that box would think the editors had 53
videos on their plates.

**Second fault, same screen.** The topic bank box lumped all `status='shot'`
topics into "Shot and ready to edit". Footage that Ushane still has to cut was
counted as ready for an editor, so the cutting queue was invisible. Ushane's
cutting work was only visible as free text typed into the weekly grid cells
("CUT & GRADE CCT (6)").

**The fix.** Four boxes that map to who is holding the ball, not to stage names:
- ✂️ **Needs cutting** = topic bank `status='shot'`. Ushane's queue.
- 🎞️ **Cut, ready to edit** = topic bank `status='cut'` (new state).
- 📋 **In our hands** = projects at video_shot, cutting_color_grading, rendering,
  editing, changes.
- ⏳ **Waiting on others** = projects at video_head_review, team_review,
  coo_check, client_review, client_changes.

The topic status cycle became `planned -> shot -> cut -> edited -> planned`.
`video_topics.status` is plain `text` with no CHECK constraint, verified, so the
new state needed **no schema change**.

**The permanent block.** A count is only honest if its label names who is doing
the work. Never write a box that means "not finished" and label it with the name
of one stage. When adding a summary tile, list the stages it includes in a
comment next to the constant, as `BB_HANDS` and `WAITING` now do.

**Reconciliation check that must keep holding:** `In our hands + Waiting on
others` must equal the old "not on drive" number. Verified live: 5 + 48 = 53.

---

## L-VID-005 — I shipped emoji as icons, against a documented rule

**Status:** FIXED 2026-08-10 for everything on the Weekly Plan. Open elsewhere.

Thulaib: "I HAVE SAID DONT USE EMOJIS USE VECTOR CLASSY ICONS". He had. The rule is
`bb-anti-ai-tells` rule 2, "Emoji as icons or bullets", and it is repeated twice in
`bb-web-learnings.md`. I used emoji anyway.

**The cause is worth more than the fix: I copied the surrounding code instead of
checking the rule.** The boxes I was replacing already used emoji, so matching them
felt like consistency. Matching existing code is not a defence when the existing
code is what the rule was written to stop. This file carries ~60 distinct emoji and
26 inline SVGs, so both patterns were present and I picked the wrong one.

Fixed with one stroke set (`VICON`/`vicon()`, `currentColor`, `stroke-width:1.7`,
matching the nav icons already in the file): the four summary boxes, the topic
status chips, and the weekly grid status pills. Verified 18 icons rendering and
**zero emoji** left in the Weekly Plan page text.

**Still open:** the rest of the system. Roughly 60 distinct emoji remain across
other pages. That is a separate sweep, not a side effect of a payload fix.

**The permanent block:** before reusing a visual pattern found in the file, check it
against the rule. An existing pattern is evidence of what was done, never of what is
allowed.

---

## L-VID-006 — the trigger I could not verify, and the viewport that lied

**Status:** FIXED 2026-08-10.

The lazy loader first used an `IntersectionObserver`. In testing it never fired, and
a **freshly created IO on the same visible element never fired either**, which is
what proved the wiring was innocent.

Two lessons, both load bearing:

1. **Do not ship a trigger you cannot drive from a test**, especially when it is the
   only path that makes an image appear. Replaced with a rect-based sweep that a
   check can call directly (`window.bbLazySweep`). It also fixed a real defect on the
   way: comments scroll inside `.comment-list`, a nested container, and a bubbling
   window scroll listener never sees that. The listener uses `capture:true`.
2. **`window.innerHeight` was 0.** Every rect test failed at once and the placeholder
   measured 2px wide. This is the exact trap already written into
   `bb-app-foundations`: if a whole set of position checks fails together, read the
   viewport before reading the code. Taking a screenshot laid the pane out, after
   which both images loaded on their own, 500x500 and 1080x1350, with no help.

---

## L-VID-002 — no self-test harness (structural gap, not a defect)

**Status:** OPEN.

Five of the six BB systems have no self-test harness. Only the Dev System does.
This system has none, which means every change here is verified by eye or not at
all. The Section 12 harness in `~/bb-systems/master-skeleton/bb-master-skeleton.html`
is the thing to port. Everything else in this file gets safer once it exists.

---

## Verified NOT a problem (checked 2026-07-30, do not re-litigate)

- **Anon read parity.** All 19 tables this system reads carry RLS with a
  `public`-role policy and anon SELECT. No repeat of L-CC-001. `clients` carries
  both `authenticated_all` and `public access`; the public policy is the one
  keeping it alive, so never drop it.
- **The Sentinel's own probes are clean.** It uses `select=id&limit=1` with
  `Prefer: count=exact` and `Range: 0-0` (line ~4176), and its detail queries name
  explicit columns (line ~4283). The watchdog is not contributing to the payload.
- **The background agent block** (line 3669 onward, `POLL_MS` 5 min) uses explicit
  column selects throughout. Clean.
- **Local matches live** byte for byte at commit `151775d`, sha1
  `48f7b8455e9d13cc5b518ecf0be7d091b60a4905`.

## Rollback for this repo

Working tree is clean at `151775d`. The rollback is:

```
git checkout -- index.html
```

Verify it by sha1, never by exit code. There is no `.gitignore` here, so no repeat
of the gitignored-rollback trap that lost the Command Centre's rollback file.

## L-VID-002 CLOSED: the self-test harness is in (2026-08-11)

37 checks in Section 12. Run `runSelfTest()` in the console or add `?selftest`
to the URL. **Green at 1280x720 AND at 375x812 with a coarse pointer.** The
mobile run is the one that counts: the field-zoom rule is coarse-only and can
never fail on a laptop, so a desktop-only green proves nothing about it.

It found five real faults on its first run, all of which would have shipped:

1. **The page walk navigated the browser out of the app.** Inspo Hub calls
   `window.open`, so the scan left the system and every later check died. It now
   skips any nav item carrying the app's own `↗` mark, which also covers the
   next external page anyone adds.
2. **The freeze check could not open an overlay.** `openProjectDetail` is
   `async`: the modal is not in the DOM on the next line. It awaits it now.
3. **The harness poisoned its own next run** by logging its own `console.warn`
   into the boot log, failing "zero console errors" with yesterday's noise.
4. **An alignment false positive** on a horizontally scrolling container, which
   is meant to hold content wider than itself.
5. **A whole second layer of emoji written as `\uXXXX` escapes**, invisible to a
   literal-character sweep. 35 of them in the agent block.

**The permanent block:** a harness is only worth what its hardest run proves.
Run it at coarse pointer, and treat "could not find the thing I test" as a
FAILURE, never a pass.

---

## L-VID-007 — the app-shell applier ships another client's identity

**Status:** FIXED 2026-08-11.

`apply_app_shell.py` copies its companion files verbatim, and its defaults are
**Total Uplift's**. Left alone, this system would have installed on a phone as
"Uplift", in the gym's `#0B1117`, with a manifest listing **13 icons when only 4
existed** and an unregistered `sw.js` commented as the gym member app.

The skill does say casting replaces the icons and the name. It is still worth a
landmine, because the applier reports success either way and nothing fails until
somebody installs the app and sees another company's name on their home screen.

**The permanent block:** after running any applier that copies companion files,
open every file it wrote. An applier's defaults belong to whoever it was written
for. Check the manifest name, the colours, and that every icon it names exists.

---

## L-VID-008 — two ways an emoji hides from a sweep

**Status:** FIXED 2026-08-11.

Sweeping emoji out of this file took three passes because they hide:

1. **As `\uXXXX` escapes.** `🤖` is 🤖 to a browser and plain ASCII to
   grep. 35 pictographs were written this way in the agent block and survived a
   sweep that had already "finished".
2. **Inside single-quoted strings.** Replacing an emoji with `${vicon(...)}`
   only works inside a template literal. In `'...'` it does not interpolate AND
   the inner quotes terminate the string. Those sites need concatenation.

**And one that bites harder:** one escape sat inside a **regex literal**,
`replace(/🤖/g, ...)`. Deleting it left `//g`, which is a line
comment, and it swallowed the `var` declaration on the next line. The error
("Unexpected token 'var'") pointed nowhere near the cause. Found by bisecting:
apply each removal alone, syntax-check, and see which one breaks.

**The permanent block:** sweep for the DECODED character, not the literal one,
and never delete a token out of a regex literal without checking what the empty
regex becomes.

---

## L-VID-009 — the safe-area inset ate the top bar instead of adding to it

**Status:** FIXED 2026-08-11. Found by Thulaib on his own phone, not by me.

The burger and the notification bell sat **1px** off the bar's bottom border.

**Measured** with a simulated Dynamic Island (`--sat: 59px`):

| | |
|---|---|
| bar height | 100px |
| padding-top | 59px |
| min-height | **56px** |
| content box left over | **41px** |
| the burger button | 40px |
| clearance below it | **1px** |

`min-height: 56px` was the height of the WHOLE bar including the inset, so the
inset was carved out of the content instead of added to it. A 40px button was
being asked to sit in 41px. Now `min-height: calc(56px + var(--sat))`, repeated
in every breakpoint that sets it. Clearance went from 1px to 9px.

**Why a laptop never showed it:** `--sat` is 0 on a desktop, so the bar is 56px
and everything fits. **This class of fault is invisible everywhere except the
one device that has a notch.**

**The permanent block:** a new check forces `--sat: 59px`, measures every child
of the top bar against both edges, and fails under 6px. It restores whatever
was there before, so it is safe to run on a live page.

---

## L-VID-010 — floating buttons covered the work on a phone

**Status:** FIXED 2026-08-11.

Two 54px circles (`#bbv-fab`, `#bb-agent-bubble`) sat 24px off the bottom right.
On a 375px screen they covered the Needs Attention panel's item count outright.
Thulaib: "It's blocking the entire view of everything."

Both removed. They were duplicate chrome: the agent alerts already have a panel
on the Dashboard and their own Agents page in the nav, so the shortcuts bought
nothing and charged rent on the screen with the least room.

**The permanent block:** a check walks every `position:fixed` element that is
at least 40x40, is not full width, is not inside an overlay, and is actually
on screen, then fails if any exist. It measures where an element IS rather than
trusting what it is called, so a drawer parked off-canvas does not false-alarm.

**The rule:** on a phone, a floating button is always covering something. If a
feature needs a permanent entry point, it goes in the nav.

---

## L-VID-007 UPDATE: the manifest was not the whole of it

Fixing the manifest text left **the gym's actual icon images in place**. The
name said BB Video System and the picture was Total Uplift's. Icons are now
generated by `~/bb-video-tools/make_icons.py` from the BB wordmark **already
embedded in index.html**, so the app icon cannot drift from what the login
screen shows. Rerun it after any logo change.

**The lesson:** fixing the label is not fixing the asset. When an applier
copies another product's identity, check the PICTURES as well as the words.

---

## L-VID-011 — the login screen was decoration: the page signed in before the PIN

**Status:** FIXED 2026-08-12. Found by a bb-rock-solid run, not by me, after a
full day of work in this file that never looked at the auth path.

`initSupabase()` called `signInWithPassword` with a shared account at boot,
before anyone touched the PIN screen. `invoices` and `costs` carry **only** an
`authenticated` policy, so that session read all finance data from the public
URL while the login screen sat on top of it.

**Verified, not assumed:** anon alone returns `[]` on both tables, so the shared
session was genuinely the escalation, not a pre-existing public grant.

**Why the fix was cheap here.** This system reads 19 tables, every one has a
public policy, and it reads `invoices` and `costs` **zero times**. The line's own
comment said it existed so "login-only tables (clients/tasks) stay readable";
both gained public policies later and nobody removed the line. It had become
dead weight that only held the hole open. **Deleting it was the fix. An auth
rework would have been the wrong tool.**

**THE PART THAT NEARLY SHIPPED HALF-FIXED.** Removing the call does **not** log
anyone out. Supabase persists the session in `localStorage`, so every person who
had ever opened the app kept a working authenticated session and kept reading
finance long after the line was gone. Proven in a browser: `sessionHeld: true`
with the call already deleted. The complete fix is three parts:

    persistSession:false, autoRefreshToken:false, detectSessionInUrl:false
    await sb.auth.signOut({scope:'local'})     // clear what is already stored
    remove any leftover sb-*-auth-token key    // for tokens the old build left

Re-verified after: `sessionHeld:false`, no leftover tokens, `invoices` 0 rows,
`costs` 0 rows, and all 8 data sets still load (136 projects, 24 clients, 500
tasks, 202 comments). **Removing a credential is not the same as revoking the
access it already handed out.**

**The permanent block:** two checks. One scans the app source for a shared login
call, one asserts at runtime that no session is held. Both proven against a
deliberately re-broken copy.

**Still open, and NOT this system's to fix:** the same credential is in
bb-smm-workspace, bb-dev-system and bb-leads-system, all on the same database,
and the string is still in bb-graphic-system. Rotating it breaks all of them at
once, so the dependencies come out first and the rotation happens last. The Dev
System genuinely needs an authenticated posture and needs the real per-user work.

---

## L-VID-012 — L-GYM-006 came back, 16 times

**Status:** FIXED 2026-08-12.

`toISOString()` converts to UTC. Colombo is UTC+5:30, so any **date-only** value
taken before 05:30 local returns **yesterday**. 13 date-only and 3 month-only
conversions were wrong, including `pillarDateStr()` (the daily pillars save
against the wrong day, and the 2PM alert reads that same field), the once-a-day
login log, the 30-day streak, and the Clients month filter, which lands on the
previous month on the 1st.

The other 36 uses are **full timestamps and are correct**. Only date-only and
month-only conversions were touched. Now `localDateStr()` and `localMonthStr()`.

**The permanent block:** a check scans the app source for
`.toISOString().slice(0,7|10)` and fails on any, plus a live assertion that
02:15 local reports today rather than yesterday.

**Both checks had to be taught not to trip on themselves.** They scan source for
a pattern they must also describe, so the first versions failed on their own
comments and example line. Fixed once, for all such checks, by scanning the
app's scripts with the harness block excluded.

---

## L-VID-013 — the pipeline moved things by itself

**Status:** FIXED 2026-08-12. Reported by Thulaib as "stuff is just getting
moved". Two separate causes, both found in `video_stage_history` rather than
guessed at.

**Cause 1: a move to the stage you are already in was accepted.**
`moveProject()` had no same-stage guard. Dropping a card into its own column
wrote a real history row and bumped `updated_at`, and because the default sort
is "recently moved (top)", the card jumped to the top of its own column.

Evidence, from live history: **11 `team_review -> team_review` rows on 06 Aug,
one person, 1.5 seconds apart.** Nobody moves 11 cards to where they already
are; that is a bulk action catching cards already in the target stage. It also
polluted the stage timings the Time Tracker and the stall agents read.

**Cause 2, the one people actually saw: the board re-sorted under them.**
The re-render fingerprint includes `updated_at`, so **any** move by **any**
teammate repainted every column and re-applied the sort. Scroll position was
preserved, the ORDER was not, so the card someone was reading slid somewhere
else every three minutes.

**The fix.** A same-stage move returns before touching the database. And during
a **silent** refresh each column keeps the order already on screen; a card that
genuinely arrived since the last paint goes to the top, which is the one
movement that carries information. A real user action (sort, filter, navigate,
manual refresh) re-sorts properly.

**Verified by doing, not by reading:**
- same-stage move: **zero** database calls, spied on `sb.from`
- different-stage move: still writes `video_stage_history` and `video_projects`
- a teammate's move during auto-refresh: order **held**
- a user changing the sort: order **changed**

**The permanent block:** three checks, and the third proves itself by navigating
to the pipeline, bumping a card's `updated_at` in memory the way a teammate's
move would, repainting, and comparing. Its first version skipped when it landed
on another page, and a check that skips is a check that proves nothing.
All three fail on a deliberately re-broken copy.

---

## L-VID-014 — fixing the UTC date bug hid every past Weekly Plan

**Status:** FIXED 2026-08-12, same day it was introduced. Reported by Thulaib as
"can't see past week work".

**This is a regression I caused while fixing L-VID-012.**

Every `week_start` ever written is a **Sunday**. `wpGetMonday()` returns a
Monday, but the old code stringified it with `toISOString()`, and Colombo is
UTC+5:30, so Monday 00:00 local became **Sunday** in UTC. Months of rows were
saved under a key one day earlier than the week they describe.

Fixing the date bug made the code ask for the real Monday. It matched nothing.
**Eight weeks of plans, 109 cells, silently unreachable.**

| Stored | Day | Cells |
|---|---|---|
| 2026-08-09 | Sun | 14 |
| 2026-08-02 | Sun | 15 |
| 2026-07-26 | Sun | 16 |
| ...8 weeks, all Sunday | | 109 total |

**The lesson, and it is the general one:** a stored value written by buggy code
is part of that bug's blast radius. Fixing the code without migrating or
tolerating the old values moves the fault from "wrong data" to "no data", which
is worse, because wrong data is visible and missing data looks like the feature
never worked.

**The fix, with no row touched.** The week is read under BOTH keys, and a save
goes back to whichever key that week already uses, so a week can never split
across two dates. A brand new week starts on the correct Monday.

**The permanent block:** a check that PROVES it by loading. Its first version
did the date arithmetic itself, recomputed the Monday from a stored Sunday, and
landed on the previous week, **failing in exactly the way it was written to
catch**. It now takes the newest stored week, loads it through the app's own
`wpGridLoad`, and asserts cells come back.

**CLOSED, found by the 6 Oct 2026 scan:** the keys are no longer Sundays. Every
row was moved to its Monday on 12 Aug 2026 and the both-keys read was removed with
it (the comment above `wpFetchWeek` in index.html). The proof, re-run 7 Oct 2026
at 00:01 Colombo time, returned 249 rows and 0 not on a Monday:

```sql
select count(*) as total_rows,
       count(*) filter (where extract(isodow from week_start) <> 1) as not_monday
from weekly_plan_cells;
```

~~**Still open, needs Thulaib's approval:** the keys are still Sundays.~~

---

## L-VID-015 — Weekly Plan carry-over (feature, not a defect)

Built 2026-08-12. Thulaib's ask was to **block saving** until last week was
clear. Built the same intent with a softer lever, and said why: a block punishes
whoever plans this week for last week's mess, on a Monday morning, and the
predictable dodge is typing junk into last week to clear it, which leaves worse
data than before. A prompt you cannot miss achieves the same thing without
giving anyone a reason to lie to the system.

**The rule, from Thulaib: only DONE is done. Delayed is not done.**
Unresolved = has content AND status is not `done`.

**Three ways to resolve, one click each:**
- **Move to this week** copies the text into this week's same editor and day and
  removes last week's row, because the work did not happen last week. If this
  week's cell already has content the text is **appended**, never overwritten:
  silently replacing someone's typing is unforgivable.
- **Done** marks last week's row done and leaves it, so the record stays honest.
- **Drop** removes it. Not done, not carried.

Plus "move all" and "mark all done" for the common Monday case.

**Only shown on the CURRENT week.** Browsing back through history must not nag
about the week before it.

**Verified against live data, then cleaned up after itself.** A disposable
`ZZ-TEST` row was created in last week and all three actions exercised on it:
done set the status and dropped it from the panel; move removed last week's row
and created this week's under the correct key with the content intact; drop
deleted a `delayed` row and confirmed delayed counts as unresolved. Cleanup left
**0 test rows**, and the panel returned to the real 5 items. No real plan was
touched at any point.

**MIGRATED 2026-08-12.** All 109 rows shifted from Sunday to the correct Monday
after checking for collisions (0) against the unique constraint on
`(week_start, editor_name, day_of_week)`. Counts unchanged: 14, 15, 16, 16, 9,
14, 10, 15. The tolerant both-keys lookup was then **removed on purpose**: left
in, a future Sunday write would be silently absorbed and the bug would hide
again. A wrong key now fails loudly.

**A second self-inflicted cut while removing it.** The removal used a coarse
region replacement (everything between a comment and the next function) rather
than precise anchors, and took `wpFetchWeek`, `wpIsUnresolved` and the
carry-over state with it. The harness caught it in one run:
`wpIsUnresolved is not defined`, and the weekly check reporting 0 cells.
**Never delete by region when the region has grown since you last read it.**

---

## L-VID-016 — a flag you never SELECT is a flag you do not have

**Status:** FIXED 2026-08-14.

NIDWIN and SANDUNU left the team. `team_members` already had an `active` column
and **nothing in the app ever read it**. Worse, when I added `isActiveMember()`
the boot query still said `select('id, name, role')`, so `m.active` was
`undefined`, `active!==false` was true for everyone, and both leavers stayed in
every assignment dropdown. **The filter looked correct and could not work.**

Caught by driving the UI rather than reading the code: logins and the Weekly
Plan grid were clean, while the Team page and the Pipeline editor filter still
listed them. One surface passing is not the feature working.

It also revealed KANEESHA had been `active=false` in the database for some time
and was still showing everywhere, because nobody was reading the flag.

**The shape of the fix that matters:** leavers are marked inactive, never
deleted. Deleting a person deletes the history of their work with them. They
vanish from anywhere you can assign NEW work and from the headcount, and their
name still appears on every project, stage move and plan cell they touched.

**Left for Thulaib:** NIDWIN still owns **2 live HIRE PANTHER videos sitting in
Editing** (JUL VID 2 and JUL VID 3). Those need a new owner. SANDUNU's 2 are
already on Add to Drive, so nothing to do there.

---

## L-VID-017 — a 17px tick box is a miss waiting to happen

**Status:** FIXED 2026-08-14.

The Weekly Plan tick box is drawn 17px so the grid stays dense. Correct under a
mouse, wrong under a thumb, and the failure is nasty: a near miss falls through
to the cell's own click handler and **drops the person into a text editor when
they meant to tick something**.

Now, on **coarse pointers only**, the row gets real height and both controls
carry an invisible 44px target. Measured after: drawn 20px, tappable 48px.

**The check is coarse-only and says so on a laptop**, the same precedent as the
field-zoom rule: "fine pointer: rule is coarse only, RUN THIS AT 390px TO PROVE
IT". A check that cannot fail for the right reason must not report a quiet pass.

---

## L-VID-018 — welcome walkthrough (feature)

Built 2026-08-20. Structure ported from `bb-graphic-system`, content written for
this system. Per `bb-onboarding-standard`.

**Three rules that came with the pattern, all of them earned elsewhere:**

1. **It fires from the SIGN-IN DOOR, never a boot timer.** In the Graphic System
   it first opened over the login screen and greeted somebody by name before
   they had proved who they were. It is triggered inside `onLoginSuccess`, where
   `currentUser` is already set. There is a check for this.
2. **Reopenable forever, from the sidebar.** That is half the feature. Whoever
   skips on day one is exactly the person asking in week two.
3. **Every number is COUNTED, never typed.** The card says "It is 13 pages"
   because it read the nav, and an **editor is told 7** because they have fewer.
   A typed number goes stale the day somebody adds a page, and a guide that
   miscounts the thing it describes loses a new person on card one.

Seven cards, answering what a new person actually arrives asking rather than
touring the menu: what this is, the Pipeline is your day, Add to Drive is the
only finish line, the Weekly Plan, Mondays, where the numbers come from, and say
so if it looks wrong.

**Verified by driving it:** all 7 cards render with icon and dots, Back hides on
card one, Skip hides on the last where the button reads Start, closing restores
body scroll, a second sign-in does NOT reopen it, the sidebar button reopens it
at card one, and Skip closes from midway. At 375px with a notch simulated the
dots clear the inset, the button is 48px and sits clear of the home bar.

**Still to build, and it is the other half of the standard:** a CHECKLIST
derived from real data. A walkthrough teaches and is forgotten by tomorrow; a
checklist changes behaviour because it is tied to things the person actually
does. Every item must be DERIVED (has this person moved a card, ticked a plan
line, installed the app), never self-reported, because an item somebody ticks by
hand is theatre.

---

## L-VID-019 — a login with no team_members row is a dead login

**Status:** FIXED 2026-08-20.

BAVITH and KAVISH were added to `USERS` and to `WP_EDITORS`. They could sign in
perfectly, and **saw an empty board**. Proven before fixing: `visibleProjects()`
returned **0** for both while RAJEEWA saw 113.

**Why.** An editor's projects are filtered by `assigned_editor_id`, which
resolves through `team_members` **by name**. No row means `currentEditorId()`
returns null, and `visibleProjects()` returns `[]`. Nothing errors. Nothing logs.
The app simply shows them nothing, forever, and **assigning them work would not
have helped**, because the assignment dropdown is also built from
`team_members`, so they could not be picked in the first place.

A login is three things in this system and all three must exist:
1. the `USERS` entry, which is the door
2. a `team_members` row, which is what work attaches to
3. `WP_EDITORS`, which is the Weekly Plan row

Two out of three looks completely working right up until the person opens it.

Rows created (BAVITH 20, KAVISH 21, both `active=true`). Admins are deliberately
exempt: they are not team members and see everything regardless.

**The permanent block:** a check asserts every `USERS` entry with role `editor`
or `video_head` resolves to a `team_members` row, and names anyone who does not.

---

## L-VID-020 — Month Recap (feature), and two bugs it exposed

Built 2026-08-21. A PAGE, not a generated document, so it reads the same
`monthDelivery` rule as the Clients page and the two can never drift apart. A
separate report generator would disagree with the app the first time either one
changed.

**The design point: "not done" is THREE different things**, and a recap that
reports one number hides the expensive one.

| | July 2026 |
|---|---|
| Made | 58 |
| Delivered | 38 |
| Started, not finished | 20 (8 ours, 12 waiting on a reviewer or client) |
| **Never made** | **58** (sold 111, created 58, 8 clients had none at all) |

**Never made is the one that hides.** Sastho sold 8, delivered 3, and had ZERO
outstanding. A stuck-work report shows Sastho as clean. Nothing on any other
screen surfaces the gap between what was sold and what anybody even attempted.

**The numbers have to reconcile or the report gets ignored.** The first version
said "38 delivered of 111 sold", which invites 111 minus 38 and produces a
number that means nothing, because 5 over-delivered videos do not offset another
client's shortfall. Now there are two clean statements instead of one confusing
one: **made = delivered + open** (58 = 38 + 20), and separately sold against
made. There is a check on that invariant.

**Two bugs it exposed, both in older code:**

1. **The archived query never selected `assigned_editor_id`.** Every archived
   project resolved to "(unassigned)", so the person who did the work lost
   credit. RAJEEWA read **26** where the database said **28**. Any per-person
   view over history was quietly wrong. Column added, plus a check.
2. **Cutting written without a number counted as 0 and rendered as a dash**,
   which reads as "cut nothing". Ushane did 5 cutting jobs in July, none of them
   numbered. It now shows "5 jobs, not counted" rather than a dash. **A number
   the system cannot compute must say so, never render as zero.**

**v2, 2026-08-21.** Rebuilt as an analytics view for the video head, who already
sees all 158 projects and already had the page, so this was purely about making
it answer a harder question: not "what happened" but **"why is this month
different from last"**.

Every headline number now carries its change, and a **diagnosis block sits at
the top**, derived from the deltas rather than written by hand. It exists to
separate three kinds of "down" that look identical in a single number:

| What the numbers say | What it means |
|---|---|
| fewer created | a planning gap, before anyone edits anything |
| same created, fewer delivered | throughput |
| more parked with reviewers or clients | not ours to clear |

Live example from July against June: *"Delivery is down 1 even though 9 more
were created. The extra work went in and has not come out yet, so it is sitting
in the pipe rather than missing."* Followed by where the extra 10 went (5 to
clients, 5 to the team) and the biggest movers by person.

Also added: a client filter across the whole page, and last month beside this
month in the workload, stage and client tables.

**One wording bug caught in testing, worth the entry.** The first version said
"on roughly the same amount created" while **9 more** had in fact been created.
The number was right and the sentence was wrong, which is the sort of small
inaccuracy that makes somebody stop trusting the whole page. A derived sentence
must state what actually happened to **both** numbers, in both directions.

---

## L-VID-021 · a shared table is not your department

**Spotted** 2026-08-21, by Thulaib, from a screenshot. The Team page read
**11 team members**: 4 graphic designers, a social media manager and a
developer, beside the 5 video people.

**Root cause.** `team_members` is one table shared by the Video System, the
Graphic System, the SMM Workspace and the Dev System. `renderTeam()` called
`activeMembers()`, which means *every active person at Business Booster*, and
the code comment above it even said so: `// Show everyone`. Nothing was broken.
The page was answering a different question from the one it was asked.

**Why it survived so long.** The six extra cards all read `0 ACTIVE · 0 DONE`,
because a graphic designer is never an `assigned_editor_id` on a video. Zero
looks like an empty week, not like a bug. The page told the truth on every card
and still gave the wrong impression as a whole.

**The two places it was not cosmetic:**

| Where | What it did |
|---|---|
| Dashboard capacity pillar | measured max load minus min load across all 11. Six people who never take a video pulled minLoad to 0 by definition, so the spread was never a fact about the video team |
| Analytics `editorStats` | seeded a row per member, then picked `topEditor` by sorting all of them. The visible table filters to rows with activity, which is exactly why nobody caught it |

**The block.** One definition, tested by MEANING and not by an allow list of
today's five names:

```js
function isVideoRole(r){r=String(r||'').toLowerCase();return r.indexOf('editor')>=0||r.indexOf('video')>=0}
function videoMembers(){return activeMembers().filter(m=>isVideoRole(m.role))}
function assignableEditors(){/* narrower: who can be HANDED a video */}
```

Hire a videographer and she appears with no code change. Hire a second developer
and he never does. `assignableEditors()` is deliberately separate and narrower,
because a videographer shoots, she does not get assigned an edit. That predicate
existed **verbatim in three places** and a fourth looser variant in a fifth;
all five now call one function.

**Two harness checks** (H13): only video people are listed, and `WP_EDITORS`
still matches the video roster. The second one catches the next hire getting a
login and a board but no row on the Weekly Plan, which is exactly how BAVITH and
KAVISH were caught the first time.

**The honest part.** Fixing the capacity pillar did **not** change today's
reading: BAVITH and KAVISH also sit at 0 active, so the spread is 31 either way.
It changed what the number means, not what it says. Do not claim a fix moved a
number without looking at the number.

**The rule.** *Any BB system reading a shared table must say which department it
means.* `team_members`, `tasks` and `clients` are all shared. A query that means
"our people" and writes `activeMembers()` is a bug that reads as a quiet week.

**Also fixed.** The role printed raw, so Ushane's card read `VIDEO_HEAD` with the
underscore showing. `roleLabel()` now strips it. A database value on screen is
the same class of tell as a placeholder reaching a client.

---

## L-VID-022 · a login that cannot be typed is not a login

**Added** 2026-08-21 with NIRVANA's account (social media manager, master view).

The ask spelled him **NIRVAAN**. `team_members` spells him **NIRVANA**. The door
does an exact uppercase match on the typed name:

```js
const u=USERS.find(x=>x.name===n);
if(!u){e.textContent=`User "${n}" not found`;return}
```

One letter and he is locked out, with an error that tells him he does not exist.
This is the BAVITH and KAVISH failure in a different coat: an account that looks
perfect on the page and does nothing for the person holding it.

**The block.** An `alt` list on the login row, matched by both the door and the
remembered-session path. One account, several spellings, never two rows:

```js
{ name: 'NIRVANA', pin: '6179', role: 'admin', alt: ['NIRVAAN','NIRVAN'] }
const u=USERS.find(x=>x.name===n||(x.alt||[]).indexOf(n)>-1);
```

Both lookups had to change. The remembered session resolves by name too, so
fixing only `doLogin` would have signed him in once and then failed on the
refresh, which is worse than never working: intermittent faults get blamed on
the person, not the system.

**Three harness checks** (H14), because aliases introduce a collision the old
code could not have: no two logins share a name, no alternate spelling points at
two people, and no two logins share a PIN. That last one matters most. Two people
on one PIN means either can sign in as the other, and every stage move then
records the wrong name in the history.

**A testing lesson worth more than the fix.** The first pass at proving this
appeared to show `NIRVAAN / 0000` signing in with the WRONG PIN. It had not.
`sessionStorage` is shared between a page and its same-origin iframes, so each
test frame restored the previous test's session at load, and the probe read that
restored user instead of the result of `doLogin()`. Clearing the store *after*
load was too late. **A security check that shares state with the thing it is
checking proves nothing.** Clear before the load, and always include a
known-bad case: `ZZZ` failing was the only reason the contamination showed up
at all.

**Role note, flagged not decided.** `admin` is the master view Thulaib asked
for, and `isAdmin()` also unlocks New Project, Edit, Archive, Restore and the
permanent Delete on archived projects. There is no look-only role in this system
today. Narrowing an explicit ask is the owner's call, so it was surfaced rather
than quietly applied.

---

## L-VID-023 · it existed, nothing pointed at it

**Reported** 2026-08-21 as *"there is no Client Review section"*. Client Review
had **28 cards** and rendered correctly the whole time.

**Root cause, two halves, both about ROUTING and neither about the feature:**

| | Measured |
|---|---|
| Client Review is column **9 of 11** on a board that scrolls sideways | `offsetLeft` 2,734px inside a 574px board, about **five swipes right** |
| The Dashboard alert that says the words "Client Review" was **not clickable** | `cursor:auto`, no handler within six parent elements |

The one thing on screen naming the stage did nothing when tapped, and the stage
itself was five screens away. Between those two, a working column is
indistinguishable from a missing one.

**This is `cc-hidden-pages` again.** The Command Centre had twelve built,
working, tested features that nothing routed to, and one was later requested as
NEW WORK because it looked like it did not exist. Taken from the CC's fix: keep
everything, add the route, add a permanent check that fails on anything a person
can be shown but cannot reach. Deliberately NOT taken: the CC's method, which
renamed and collapsed nav. Nothing here needed collapsing.

**The two routes.** A stage filter on the Pipeline, matching the five filters
already in that row rather than inventing a control; and the alert cards
themselves, which now open the Pipeline already filtered.

**The trap inside the fix.** Three of the five agents query MORE THAN ONE stage:
Changes Queue asks for `in.(changes,client_changes)` and Unassigned asks for
five. The first version of `AGENT_STAGE` mapped each to a single key, so tapping
Changes Queue would have shown 4 of 9 and looked like the rest had vanished:
**the same disease as the bug, introduced by its own cure.** The filter now
accepts a comma list. The dropdown still offers single stages; only the alert
route sets a set, and the control relabels itself "Changes + Client Changes" so
the board never silently shows a subset. Deadline Alert stays deliberately
unrouted because it spans every stage.

**Known and intended:** the board is not age-filtered, so Changes Queue counts
**8** (unaddressed 48h+) while the two columns total **9**. The alert is about
what is overdue; the board is the whole queue.

**Two checks (H15).** Every stage is selectable, and every alert points at
stages that exist, validating **each key in the list**, not just the first.

**And a lesson about the check itself.** The first version read `AGENT_STAGE` by
bare name, but that map lives inside the agent closure, so the check was
permanently green and permanently blind. It is now published on `window` for the
harness to read. The second version fell back to "is `stage` a key in FILTERS",
which passed while the dropdown could have been deleted outright. It now reads
`renderPipeline.toString()`. **Proven against the pre-fix file: FAIL before,
PASS after.** A check nobody has watched fail is not a check.

**Also cleaned:** all five agent names carried a leading space or a stray
`️` where an emoji was stripped, so they rendered as " Editing Stall".

---

## L-VID-024 · the total counted the wrong thing, and my own fix made it worse

**Reported** 2026-09-04 by Thulaib: the Weekly Plan footer should show videos
completed per day and for the week, and it should show cutting. The footer read
**TOTAL VIDEOS THIS WEEK: 2**. Adding the cells by hand gives **22 of 23**.

**Two faults in `wpCountVideos`, one of them mine.**

| | What it did |
|---|---|
| 1 (mine, L-VID-015) | It read the RAW cell text. The tick boxes prefix every done line with `[x] `, and a line starting with `[x]` does not start with a digit. **The moment a line was ticked it left the total.** Done work counted zero; unticked work counted. The number was "planned and not yet done", labelled as the opposite |
| 2 (older) | It only read a LEADING number. Half the history is written the other way: `SO 1`, `LEON 8`, `CCT 3`, `AM 2`. All of it counted zero, for months |

Nobody could have said what the footer measured. It was wrong in both
directions at once, which is why it never looked wrong enough to report.

**Why my fix caused it.** L-VID-015 changed the STORAGE format (a prefix on the
line) and updated every reader I knew about. The counter read the raw string,
not the parsed items, so it was not on my list of readers. **A format change is
not done when the writers are updated. It is done when every READER goes
through the parser.** `grep` for the column name, not the function name.

**The grammar now**, one parser (`wpLineKind` + `wpItems`), every reader on it:

```
3 CF                 video, planned 3, done 0
[2/3] 3 CF           video, planned 3, done 2        (new: part done)
[x] 3 CF             video, planned 3, done 3
LEON 8               video, number after the code counts too
CUT & GRADE CCT (6)  cutting 6, brackets belong to cutting
AM SHOOT             a shoot, no video count
COMPLETE ALL PENDING WORK   a task, no video count
sort SO clips (10)   a task: a bracketed number is NEVER videos
```

**One source of numbers.** `wpWeekStats()` feeds the footer, the WEEK column
and the strip. The week is the sum of the days, and the harness asserts it is
also the sum of the people (bb-number-lock). Live on 31 Aug: week 22 = days 22 =
people 22 over 23 cells.

**Part done.** "We gave Rajeewa three Cherry Fish, he did two, one had to
pass." Tap the `0/3` chip, pick 2. The move arrow moves WHAT IS LEFT: today
keeps `[x] 2 CF`, tomorrow gets `1 CF`. The Monday carry-over does the same.
The number stays where the person wrote it: `LEON 8` done 5 carries as `LEON 3`.

**Alerts.** A DB trigger (`bb_notify_on_plan`) queues a push when somebody ELSE
adds work to a person's day. A tick, a `[2/3]` mark and a number going DOWN stay
silent; a number going UP alerts as `+2 CF`. Five days filled in a row fold into
one alert. **Proven inside a rolled-back block** (six steps, one queue row, body
`THULAIB added to your Friday: 3 CF · Friday: +2 CF · Friday: CUT AND GRADE AM`).

**The trigger's own bug, caught by that proof.** The first version declared a
plpgsql variable named `body`, the same as the queue column. Inside the debounce
UPDATE Postgres raised an ambiguity error, and the `exception when others`
handler ate it. The first alert was created and every later addition was
silently dropped. **A "fail silently" handler hides exactly the bug you most
need to see. Never name a variable after a column in the same function, and
never trust a trigger you have not watched fold.**

**Why nobody gets these alerts yet.** RAJEEWA, RAMANI, BAVITH and KAVISH have
**zero phones registered**. Every push to them this week logged `no phone
registered`. The pipeline itself works: NIRVANA 20 of 20 delivered. The step
that is missing is human: install the app, tap "Alerts off, tap to turn on".

**Checks (H16).** The exact regression line `[x] 3 LEON` still counts; a
trailing number counts; brackets, shoots and tasks count no videos; a part-done
line round-trips byte for byte; the remainder keeps its number where written;
week = days = people; `#weeklyplan` deep-links to the plan.

**Deliberately NOT taken:** the SMM Workspace's one-row-per-task table and the
`bb_week` spine. Both are the "right" shape, both orphan 109 weeks of history
plus the carry-over and cutting tracker, and `bb_week` is authenticated-only
while this app reads as anon (0 video rows since 3 Aug: the spine is dead for
video). The text model with a progress prefix keeps every row ever written
readable in the database and parseable in the app.

---

## L-VID-025 · undo, and the two videos that vanished from Team Review

**Reported** 2026-09-04: *"there was two videos in team review, and it got moved
away. And we don't know which two was that."*

**Finding them: "the latest two" would have been the WRONG two.** The naive
answer, the last two rows to leave `team_review`, gives pid 342 (a Waverley
video) and pid 374. Rebuilding the ROOM over time tells a different story:

```
13:09:20  AUG VID 5 out            2 left in the room
13:27:41  JUL VID 3 | TES 02 out   1 left
13:28:22  JUL VID 4 | TES 01 out   0     <- the room emptied here
14:28:19  SEP VID 1 in             1     <- a separate solo transit
14:29:23  SEP VID 1 out            0
```

The pair that **sat there together and left together** is 374 and 375, both
BS WITH LEON, moved out by TIANA 41 seconds apart. Video 342 arrived an hour
later, alone, and left after 64 seconds. Restored 374 and 375.

**Reconstruct the occupancy, do not sort by time.** A history row records
ENTERING a stage, so a stay is `[entered_at, next row's entered_at)`. Turn
those into +1 and -1 events, run a window sum, and the moment the count goes
to zero names the cards. Sorting departures by time answers a different
question and looks just as plausible.

**A MISTAKE I MADE INSIDE THIS FIX.** My restore was raw SQL, and SHIARA had
already moved 374 back herself two minutes earlier. The app refuses a move to
the stage a card is already in (L-VID-013); **my SQL walked straight past that
guard** and wrote a second `team_review` row, so the card had a
`team_review -> team_review` pair polluting its stage timings. Merged the
redundant row into SHIARA's and gave her row the time back. **A raw write is a
new caller, and it inherits none of the guards the app has learned.** Check the
current value before writing it.

**THE UNDO FEATURE.** Prior art: BB had none. The nearest thing was
`moveProject` itself, which already keeps `old` and puts the card back when the
write fails, a one-step undo that was never exposed.

| Rule | Why |
|---|---|
| Reverses through `moveProject` | the history row and `completed_at` behave exactly as a human move, and the trail keeps BOTH the mistake and the correction. Deleting history would be lying about what happened |
| In memory, this session only | a stack that survived a reload would let somebody undo a colleague's move from three hours ago, a worse accident than the one it fixes |
| A bulk move is ONE undo | and each card returns to ITS OWN previous stage, because a bulk move can start from five different columns |
| It re-applies `editorCanMove` | **found while building: that gate lives in the DROP HANDLER, not in `moveProject`.** Any caller of `moveProject` bypasses it |

**Still open for Thulaib:** the editor gate belongs inside `moveProject`, not in
one caller. Moving it touches a shared function with four other callers and is
its own job. Until then, every new caller must remember the rule, which is
exactly the shape of fault that recurs.

**Reached three ways** (L-VID-023): the bar, a Pipeline button and Ctrl+Z. The
bar hides after 14 seconds; the STACK does not, so a mistake noticed later is
still fixable. The Pipeline button renders its hidden state from the stack,
because the board repaints after every move and a button built hidden stays
hidden.

**Six checks (H17)**, including one that asserts a reversal never records a new
undo, or the button would push its own opposite and never finish.

**Proven live:** JUL VID 4 moved team_review to changes at 14:50:14 and back at
14:50:18, both rows in the history, card where it started.

---

## L-VID-026 · the notification map, and the column that made it possible

**Built 5 September 2026** on Thulaib's spec. The Video System had **two**
notification rules covering twelve stages. Ten stages told nobody, including
`changes` and `client_changes`, so when a client asked for changes the editor
who had to make them was never told.

**The blocker was not the rules. It was that "the head" could not be said.**
`team_members.role` marks Ushane as `video_head` and nothing else. Farhath reads
`Graphic Designer` like any designer, and both SMMs read `Social Media Manager`.
Three of BB's four heads were invisible to the database.

**Thulaib approved `is_head boolean`. This shipped `head_of text` instead**, the
same one column, because a boolean says somebody is a head and cannot say head
of WHAT. A video card has to find the video head, not the graphic one. Non-null
means head, and the value names the department. Flagged to him rather than
swapped quietly.

Second column, `bb_notify_rules.notify_roles text[]`, with the literal token
**`head`** resolving to the head of that card's own department. So no rule
names a person, and a change of head needs no rule change. Every existing rule
defaults to `'{}'` and behaves exactly as before.

**The map now live, proven on a real card and rolled back:**

| Moves to | Who is told |
|---|---|
| Video Shot | the head |
| Editing | the editor |
| Video Head Review, Team Review | the head |
| Changes | the editor and the head |
| COO Check | **Shiara** and the head |
| Client Review | the head, **the owning SMM**, Thulaib |
| Client Changes | the editor, the head, the SMM |
| Add to Drive | the editor, the head, the SMM, Thulaib |

`cutting_color_grading`, `rendering` and `posted` alert nobody **on purpose**:
Ushane cuts himself, rendering is a machine step and posting happens outside BB.
A silent stage is a decision on paper, never an oversight.

**The bug inside the build.** The pre-existing `client_review` rule had
`notify_client_smm = false`, so the single most important line in the whole spec
(Shiara passes it, the SMM sends it) reached the head and Thulaib but **not the
person who actually sends it**. Caught only because the proof printed the
resolved names per stage instead of reporting that rules had been inserted.
**Print who a rule RESOLVES TO, never that it exists.**

**Weekly Plan completions.** v2 of `bb_notify_on_plan` opened with a self-edit
guard that returned early, so ticking your own line told nobody. Completions now
run on their own path that fires on a self-tick and alerts the video head, while
additions keep the guard. A `[2/3]` part mark stays silent: progress is not
completion, and telling the head about every increment is how a channel gets
muted. Proven: self-tick alerts, part mark does not, a second completion folds
into the same alert, and the head ticking his own line alerts nobody.

**`bb_notify_stuck_work` split by department.** It sent one 08:00 push carrying
both video and graphic counts to Thulaib and Ushane, so the video head was told
about graphic jobs every morning. Two messages now, heads resolved through
`head_of`. **The first proof printed "1 graphic have waited"**: a grammar
mistake in a notification reads as a machine talking, which is how people stop
reading them. Fixed before it ever sent.

**Already done by another chat, do not rebuild:** `bb_notify_on_reassign` on
both video and graphic, with the guard that suppresses the alert when the stage
moved in the same update so nobody gets two pushes for one action. That closed
the biggest hole in the video system while this was being written.

---

## L-VID-027 · the data cleanup, 5 September 2026

Three changes on Thulaib's yes, all reversible, all proven by a number rather
than a claim.

**66 stage-history rows MERGED, never deleted.** A run of consecutive rows in
the same stage for one project is one visit recorded several times. The earliest
row of each run keeps the summed seconds and the last exit. Proof: **105,158
hours before, 105,158 hours after**, 2,710 rows down to 2,644, and **zero**
consecutive same-stage rows left. Backup in
`video_stage_history_backup_20260905`, so one insert undoes it.

**28 duplicate copies stopped counting.** Five clients read over contract
because a duplicate of each video also sat in Add to Drive. `inTargetMonth()`
returns false when `target_month` is null, so clearing the month removes a copy
from every count **while the row, its stage and all its history stay exactly
where they are**. Nothing was deleted or restaged. Backup in
`video_dupe_month_backup_20260905`. Double-counted deliveries left: **0**.

**Which copy survives is not obvious and the obvious rule is wrong.** The
surviving copy is the one with the MOST stage history, because that is the one
the team actually worked. On 21 August "delete the higher id" was checked
against the data and found **backwards in 18 pairs out of 19**. Never choose
between duplicates by id.

**One pre-existing oddity, not caused by this:** a delivered row titled "HH"
with no month. It counts towards nothing and looks like a test row.

**Two HIRE PANTHER videos reassigned from NIDWIN to USHANE**, both sat in
Editing owned by someone who left on 14 August. This was also the first live
proof of `bb_notify_on_reassign`: one alert, "2 items moved to you", debounced
from two updates into one.

---

## L-VID-028 · three reported faults, three different real causes

**1 · The notification panel hid behind the page. It was never a z-index number.**
`.topbar` carries `backdrop-filter`, and **a backdrop-filter creates a stacking
context**. The panel lived inside the topbar, so its `z-index:120` was scoped to
that context, the topbar itself was `position:static; z-index:auto`, and every
later element in the document painted over it. **Raising the number could never
have worked, and it was measured: setting the topbar to z-index 400 changed
nothing.** Moving the panel to `document.body` fixed it on the first try, so it
is now a child of body, positioned from the bell's own rect.

**The rule: when a child will not rise above its neighbours, look at the
ANCESTORS for a stacking context, not at the child's z-index.** `backdrop-filter`,
`filter`, `transform`, `opacity` below 1, `will-change` and `contain` all create
one. The BB glass topbar is on every system, so this bug is portable.

**2 · The bell could not be tapped on a phone.** It was **36 by 36** in the
mobile block, under the 44px floor bb-app-foundations has required since
9 August, in the hardest corner of a screen to hit. Nothing was covering it:
measured with `elementFromPoint`, the bell WAS the top element. It was simply
too small. Now 44.

**3 · "Add to Drive does not increase the client's bar" is not a bug.** A video
counts for the month it is TAGGED for, never the month it was finished
(L-VID-003, and that rule stays). Waverley has nine delivered videos: three
tagged September, four October, two August. The Clients page shows September,
counts three, and is right. **The fault was that the system never SAID so.**
The move toast now names the month a delivery counted for, and the Clients page
lists what landed in other months. Fifty delivered videos are tagged July.

**Also found while scanning, both standing house rules with nothing enforcing
them:** 19 em dashes and 14 emoji used as icons in copy the team reads daily.
Both are now zero, and **both now have a check** (H19). `guard.py` does not test
either, and the em dash rule has been in CLAUDE.md the whole time. A rule that
lives only in a document is a hope.

**Three of my own checks were wrong when first written, and each failed loudly
rather than passing quietly, which is the only reason they were caught:**
- one read `renderNotifications` when the code lives in `toggleNotifPanel`
- one ran a regex over the whole file at once, so a quote on one line matched a
  dash in a comment twenty lines later: 20 phantom hits
- one looked for a CSS rule inside `APPSRC`, which is **script text only** and
  can never contain CSS. It now builds the real element and reads what `::after`
  computes to, which is the actual surface

**And one honest-failure improvement.** The tick-box check reported "NO TICK BOX
ON SCREEN, this check proved nothing" every Monday, because no plan is written
yet. It now tells "no plan this week" apart from "broken" and measures the rule
instead. **A check that cannot see its subject must say which of the two it is.**

90 checks, 0 failing.

---

## L-VID-029 · a harness that cries wolf is worse than no harness

**Found by an outside audit on 7 September 2026**, not by me. It ran this
harness **signed out** and got **13 FAILED of 88**. Every one was false. Nothing
was broken. The checks simply had no data to look at.

The worst one was mine:

> "Access: every editor login can actually be assigned work.
>  **no team_members row for USHANE, RAJEEWA, RAMANI, BAVITH, KAVISH,
>  their board will be empty**"

All five exist and are active. The harness had loaded zero rows because nobody
was signed in. That check exists to catch exactly the Bavith and Kavish fault,
and it accused five real people of it while everything was fine.

**Eight of the thirteen admitted it in their own text**: "this check proved
nothing", "NO CARDS ON THE BOARD", "not proven". They were still counted, shown
and coloured as FAILURES.

**Two rules were in conflict and both are right.**

| | |
|---|---|
| A check that examined nothing must NEVER be green | `checks-must-watch-the-right-surface` |
| A check that cries wolf teaches people to ignore it | this audit |

Two states cannot hold both. **Three can:**

- **PASS** looked, and it was fine
- **FAIL** looked, and it is broken. The only state that alarms
- **COULD NOT RUN** did not look, and says why. Never green, never alarming

`blind(name, why)` sits beside `ok()`, `okData()` wraps the five checks that
need a signed-in session, and the verdict reads **"75 passed, 0 failed, 13 could
not run"**. A skip is always reported and never counted as a pass, so green
means nothing is broken, not that everything was examined.

**Proven both ways.** Signed out: 88 checks, **0 failed, 13 could not run**.
Signed in: 90 checks, **90 passed, 0 could not run**.

**Three traps found while fixing it, all the same shape: having rows is not
having a surface.**
- The sidebar does not exist until sign-in, so two app-foundations checks were
  measuring a nav item that was never built.
- `_wpCells` can hold rows from an anon read while no grid is drawn, so my first
  fix called that "a real fault".
- The grid can render with **no editor rows at all**, because signed out
  `wpVisibleEditors()` returns an empty list. A table with no rows is still
  nothing to measure.

**And a testing trap that cost two wrong readings.** The tab restored a session
from `sessionStorage` at load, so clearing it afterwards was too late and a
"signed out" run was really signed in, reporting 90 of 90. Clear before the
load, never after. This is the second time this exact contamination has produced
a confident wrong answer in one week.

---

## L-VID-030 · "the client page is wrong" was the page being right

**Reported** 7 September: Waverley shows **nine** videos in Add to Drive, so
August should read 4 of 4 and September 4 of 4.

**It should not, and nothing is broken.** Waverley is **August 2/4, September
3/4, October 4/4**. The nine are **October's four, finished early**, plus three
and two. Every title matches its tagged month exactly, checked row by row, so
the tagging is right and the counting is right.

What is genuinely open: AUG VID 2 waiting in Client Review, AUG VID 4 in
Changes, SEP VID 1 in Video Head Review, which is Ushane's own queue.

**This is not a Waverley problem. SEVEN clients have the same shape:**

| Client | Unfinished | Already complete |
|---|---|---|
| GUIDING STEPS COLLEGE | March 1/4 | May 5/5 |
| AUTO MUSEUM | May 0/1 | June and July 4/4 |
| BELLVANTAGE | May 0/2 | July 2/2 |
| WAVERLEY | August 2/4 | October 4/4 |

**The real fault is VISIBILITY, not arithmetic.** The Clients page shows ONE
month. The moment a new month starts, a half-finished old one stops being on
anybody's screen, so the team moves on and the stragglers sit there for months.
Guiding Steps has had three of four March videos open since March.

**The fix is to make it impossible to miss, not to change any number:**
- a month strip on every client, `Aug 2/4 BEHIND · Sep 3/4 BEHIND · Oct 4/4`
- a banner on the Clients page naming every client that finished a later month
  before an earlier one

**The rule this establishes, and it belongs in every BB system that shows a
month at a time: a period view must say what it is NOT showing.** A dashboard
scoped to one month silently hides every earlier month's unfinished work, and
"we are 4 of 4 this month" reads as healthy while March is still 1 of 4.

**Also built, Thulaib's ask the same day:** Drive Links now filters by pipeline
stage, and **the stage picks the link type by itself**. A video at Client
Review or Add to Drive is finished work, so the page switches to Final Videos;
an early stage switches back to Raw Clips. It says why in one line, and the
type tabs stay clickable so the guess is never a cage.

90 checks, 0 failed.

---

## L-VID-031 · the column said lines and counted days

**Asked** 7 September: "on the Month Recap, what does Plan lines done mean?"

It meant **days**, not lines. The header read **Plan lines done** while
`rcAddPlan` counted `cells`, and a cell is one person for one day. So a day with
three of four lines finished scored **zero**, and a person who had ticked most
of their week could read `0 of 5`.

It was correct when it was written, because a whole day was the only thing that
could be marked done. The tick boxes (L-VID-024) gave every LINE its own state
in August, and this reader was never updated. **That is
`format-change-update-every-reader` again, in the same file, five days later.**

Now it counts real items through `wpItems`, the one parser, and shows the days
figure beside it rather than instead of it:

    Plan lines done
    0 of 8 · 0/5 days closed

**A NaN I introduced fixing it, caught only by reading the rendered table.**
`m.people[nm]` is filled by the VIDEO pass first, so anybody who delivered a
video already existed **without** the new `lines` fields, and `++` on undefined
gives NaN. `p.lines ? ... : '—'` is falsy for NaN, so **RAJEEWA's entire plan
column silently went blank** while KAVISH, who had no videos and so was created
fresh, looked fine. Any field added to a shared accumulator must be defaulted
where the object may ALREADY exist, not only where it is created.

**And a reading trap worth keeping.** The recap first showed 7 lines and 4 days
against a database holding 8 and 5. Nothing was wrong: the team was editing the
plan while the page held a fetch from load. **Before calling a count short,
re-fetch.** On a live shared board the screen is always a photograph, never the
thing itself.

90 checks, 0 failed.

---

## L-VID-032 · "0 of 0" while five cutting jobs were planned

**Asked 9 September: is the Weekly Plan summary right?** Four of the five
figures were exact, checked against the database row by row:

| On screen | Database |
|---|---|
| Needs cutting **128** | 128 topics at `shot` |
| Cut, ready to edit **0** | 0 topics at `cut` |
| In our hands **42** | 42 projects in our stages |
| Waiting on others **51** | 51 projects with a reviewer or client |
| Edited this week **2 of 24** | counted by hand: 24 video lines planned, 2 ticked |

The three boxes are also mutually exclusive and exhaustive: 42 + 51 + 131
delivered = 224, the whole live board.

**The fifth was wrong in the way that matters. "CUT & GRADED 0 of 0" while
FIVE cutting jobs were written for the week and Ushane had already ticked one.**

Both zeroes were arithmetically correct. `parseCutLine` only yields a number
when the line carries a bracket, and this week nobody wrote one: "CUT AND GRADE
CLOVE", "CUT AND GRADE TTM", "LEON CUT AND GRADE". So no VIDEO count could be
made, `cutPlan` was 0, and the honest arithmetic printed a sentence that reads
**"no cutting was planned"** to every human who sees it.

**Jobs and videos are two different quantities.** A cutting line always counts
as one job; it only counts as videos when somebody writes the number. The
footer now reports `CUT & GRADED 1 of 5 jobs` and names the gap underneath:
*five cutting jobs carry no number, so no video count can be made from them.*

**The rule, which is the same one as L-VID-030 in a different costume: when a
number cannot be computed, say that, never print zero.** A zero is a claim
about the world. "Not countable" is a claim about the data. They look identical
on screen and mean opposite things.

**And a fault in my own harness, seen only because I looked at the screen.**
The undo check calls `bbuRecord()` with two fake cards, then empties the stack
array. `bbuRecord` also DRAWS the bar, so every self-test left a phantom
**"2 cards back out of Team Review"** sitting over the Weekly Plan, offering an
Undo for two cards that never existed. The check now clears the bar and asserts
it is gone. **Test state you can SEE is still test state**, and an array being
tidy is not the same as the screen being tidy.

93 checks, 0 failed.

---

## L-VID-033 · the app had not seen a recent stage move in months

**Asked 9 September for per-person monthly workload.** Building it uncovered a
fault older and wider than the feature.

**`DATA.stageHistory` was fetched `.order('entered_at', {ascending: true})` with
no limit. Supabase caps any select at 1000 rows.** The table was at 2,644. So
the app held the **OLDEST thousand** rows and had gone blind to every recent
stage move. Nothing errored. Every derived figure looked plausible.

**Fourteen places read that array**, including the in-app notification list, the
project timeline in the detail modal, the stall counts and the Month Recap.

Ordering is now DESCENDING, so the newest are guaranteed present. **A limit
cannot fix it: `.limit(5000)` is ignored, the server cap is 1000.** For anything
that must be exact, fetch a scoped window and PAGE it.

**The Month Recap now does exactly that**, fetching the two months on screen and
paging past the cap. Read from the shared window, August gave USHANE **332**
moves. The truth is **445**. A month total taken from a truncated window is
silently short and looks perfectly reasonable.

**Two checks (H21):** the window is not truncating, and the newest move on
record is under 14 days old. The second one is the real catch: a stale window
has a fresh-looking row count and an old newest row.

**Colombo, not UTC, again.** My first comparison against the database showed my
own figures wrong by 37 rows. They were right. The SQL grouped by UTC while the
app buckets by local date, and 31 August after 18:30 UTC is 1 September in
Colombo. Verified with `at time zone 'Asia/Colombo'` and the app matched
exactly. **When a client-side count disagrees with SQL, check the timezone
before changing the code.**

**And a process fault of my own.** A patch script asserted, failed on its SECOND
anchor, and never wrote the file, so the FIRST change was silently lost. I then
built on top as though it had landed, and the recap kept reading the truncated
array while I believed it did not. **An all-or-nothing script must be re-run to
completion or its earlier edits verified in the file, never assumed.**

**What the data still cannot answer.** BB records no assignment history: only
the CURRENT `assigned_editor_id` exists. So "what was given to this person in
September" is unanswerable, and `Delivered` credits whoever holds the card
today. `Moves made` is the fairer measure because it is written at the moment
the person acts and a reassignment cannot rewrite it. The panel says so on
screen rather than leaving the reader to assume.

95 checks, 0 failed.

---

## L-VID-035 · Last week is not finished listed finished work, then Drop and Move erased it

**Reported 14 September 2026** from a screenshot: 11 rows under "Last week is
not finished" although Ushane had ticked almost everything.

**Root cause, proven from the rows.** Since the tick boxes (L-VID-024) "done"
lives on each LINE as `[x]`. `wpIsUnresolved` still asked whether the whole
DAY carried `status='done'`. Ramani's five days were `[x] NOT AVAILABLE` with
the old Delayed status, so the panel listed them and printed "nothing left",
because nothing was left. **Same class as L-VID-024's own note: a format change
must update every READER.** A second reader had the same fault: the cutting
roll-up counted a cut as done from the day's status.

**Three more faults behind the same buttons, found by reading them:**

1. **Move and Drop DELETED the whole day.** The comment said "Done lines stay in
   last week where they belong" and the next line deleted the row. Rajeewa's
   Friday was `3 LEON` plus a ticked `1 TTM`: either button would have erased
   the finished TTM from last week and from the Month Recap.
2. **Move landed Friday's leftovers on THIS Friday.** Ushane was retyping them
   onto Monday by hand, which the rows show (Bavith's `2 CLOVE`).
3. **Move all could overwrite itself.** Several of one person's days merging
   into one cell were each built from the content before the previous merge.
   Harmless while targets were per weekday, fatal the moment they share one.

**The block.** `wpCarryLeft` (unticked, not an absence) decides what carries,
`wpCarrySplit` decides what moves and what stays. Both buttons settle last
week by keeping the ticked lines with the day marked done. Move lands on today,
skips a line already typed there and refreshes the local copy after each write.
Done ticks every line so the grid and the recap agree with the panel. A failed
write now throws instead of toasting success.

**Proven.** Real last week: 11 rows became 6. A throwaway 2030 week: `[x] 1 TTM`
and `[x] 2 CF` stayed, `3 LEON` was not doubled, three days merged into one
cell with nothing lost, every test row deleted. Four checks; with the old rule
put back, two go red. 99 checks, 0 failed.

---

## L-VID-036 · a dropped connection wore a red alarm while the evidence never left the laptop

**Seen 21 September 2026, 21:38.** A red bar: "System issue detected (4):
daily_pillar_state: load failed" three times over.

**Nothing was broken.** Anon can read the table (HTTP 200), there is exactly one
row for Ushane for the day, saved at 17:30. No duplicate person plus date
pair exists anywhere in 91 rows. The browser simply could not reach the server
for a moment, most likely a laptop waking with the page open.

**Fault one: a transport failure was dressed as a database fault.** Chrome says
"Failed to fetch", Safari says "Load failed" and supabase-js hands both back in
the same shape as a real answer from Postgres. `bbReportDbError` reported every
one as `db_write`, which is loud and raises the bar. The Sentinel's own table
checks have always treated that as weather and logged it quietly. Two doors,
two different verdicts on the same event. A reply carrying a Postgres code such
as 42501 still raises the bar, because that IS the server answering.

**Fault two: quiet issues were still counted on the bar.** They were pushed into
the issues list before the quiet flag was read, so one real fault dragged three
connection blips onto the screen. The count read four.

**Fault three, the one that matters: NOT ONE of the four reached
`system_bug_log`.** The estate has logged nothing real since 9 September. The
write path is fine, proven by an insert that returned 201. The reason is
circular: the fault WAS a lost connection. The report was posted over that
same lost connection, with `.catch(function(){})` on the end. **This is the 9
September lesson repeating one layer down: silence reads exactly like health.**
There is now an OUTBOX. A row that cannot be sent is kept in `localStorage`, at
most 20, then flushed on the next open. Proven end to end: with every POST to the
log forced to fail, the row was held, and when the line was restored it arrived
as row 103.

**Fault four: the pillar loader had no retry**, so a screen that reloads itself
reported four times in an evening. It now tries again after 4 seconds and only a
second failure is worth a word.

**And what the harness found while it was open, none of it caused by the above:**

- **KAVISH was set inactive with two open videos still in his name**, #420 and
  #383. Nothing said so. He stopped appearing and the work stopped appearing
  with him. New check, and it is RED until somebody reassigns them.
- **The Weekly Plan grid was a hardcoded list of five names** and still offered
  KAVISH a column. It is now derived from the roster, plus anyone holding work
  in the week on screen so history is never erased. Grid rows went 5 to 4.
- **One check was wrong, not the app.** "cutting jobs are counted" asserted
  jobs >= videos, which assumes a job never holds more than one video. "CUT AND
  GRADE BELL (4)" is one job carrying four, so a true week of 3 jobs and 7
  videos read as a failure. Third time a check in this file has accused the app
  of the checker's own mistake. It now asserts what is true: videos cannot exist
  without a job.

**Proven.** Guard PASS. Both new checks go red when the old behaviour is put
back. Click path on the bar: appears, Details opens, panel closes, bar survives,
× dismisses, a later blip does not resurrect it, plan cells still take a click.
102 checks, 1 failed, and that one is the two videos waiting to be reassigned.

---

## L-VID-037 · Needs cutting read 244 because it counted a list nobody moves

**Reported 28 September 2026** from a screenshot of the four production boxes
on the Weekly Plan: Needs cutting 244, Cut ready to edit 2, In our hands 38,
Waiting on others 72.

**Two sources, never reconciled.** The two right boxes read pipeline CARDS by
stage. The two left boxes read video TOPICS, the checklist on each client page
(planned, shot, cut, edited). They counted every topic ever ticked Shot back to
April. A topic is ticked Shot at the shoot and then never touched again. Only 2
of 355 topics had ever been ticked Cut. **184 of the 244 already had a card in
the pipeline for the same client and month, most of them on Drive.** Meanwhile
the pipeline itself held 0 cards at Video Shot: a card is BORN at Video Shot
(178 of 179 cards made since 1 August), so the answer was always in the cards.

**Also a double count.** In our hands included Video Shot and Rendering, which
are the stages the two left boxes are about.

**The block.** `WP_BOXES` puts every open stage in exactly one box and Add to
Drive in none. Topics only add what the pipeline cannot see yet: per client and
month, topics filmed (Shot, Cut or Edited) minus cards tagged that month,
counting only this month and last. Anything older or on a client who
has left is reported in a grey line under the boxes rather than hidden or
counted. Each row now opens the pipeline filtered to exactly the cards it
counted. A row made only of topics opens the client page instead.

**Proven.** An independent count straight from the database gave 24, 1, 37, 72
with 40 old topics and 5 on churned clients. The rendered boxes read the
same. Clicking In our hands for Clove Wadduwa opened 6 cards in 3 columns.
Bellvantage in Waiting opened 8. Three checks: every stage in one box, the boxes
hold every open card once (110 of 110), a topic with its card is never counted
again. With the old box stages put back, the first check fails and names
video_shot and rendering. 105 checks, 1 failed. That one is still the two
videos in KAVISH's name.

**Known and left alone.** The Video System does not route by URL, so the phone's
Back button leaves the app rather than returning to the Weekly Plan. That is true
of every page, not only these rows.

**One page for the team:** `~/Downloads/BB-Video-Production-Boxes-Explained.pdf`,
built by `~/bb-video-tools/make_boxes_onepager.py`, which computes every figure
from the database with the same rule and refuses to build if the boxes do not add
up to the open cards.

## L-VID-038 · a late tile looked like a fresh one. The clock that judged it could be reset by a typo fix · BUILT 2026-09-29

**Asked by Thulaib.** A tile over 48 hours in one stage turns red and alerts us. A
tile in Add to Drive turns green.

**What was there.** The dashboard counted stuck work by `updated_at`. Any edit to a
card resets that, so a video three weeks in Editing looked new the moment somebody
fixed its title. 13 live tiles had been edited after entering their stage.

**The block.** `@@BB_STAGEAGE_BEGIN@@`, cast from `~/bb-systems/stage-age/`. The clock
is the open row in `video_stage_history`. Saturday and Sunday are not counted. Colours
are repainted in place, never by rebuilding the board.

**Proven.** In a real browser on live data at 1440 and 390 wide: 245 tiles, 81 red,
7 amber, 125 green, 0 page overflow, 0 errors. The database view `bb_stage_late`
counts the same 81. Eight checks in the self-test. With the class taken off the tile
two of them fail by name. Full self-test 114 checks, 2 failed: the test rig blocking
the service worker and the two videos still in KAVISH's name, both known.

**Known and left alone.** 3 of 245 live tiles have no open history row and fall back
to `updated_at`. The harness reports the cover as a number.

## L-VID-039 · a video pulled back out of Add to Drive still counted as done · FIXED 2026-09-30

**Symptom.** Rajeewa's team card said 36 videos done in September. The pipeline history
said 35. Ramani's said 9 against 8.

**Root cause, two of them.** The move stamped `completed_at` on the way into Add to Drive and
never cleared it on the way out, so five live videos pulled back for more changes still
counted as finished. The card also counted only unarchived videos. Finished videos are
archived after three days, so its number shrank as the month went on. The Graphic System
has cleared the date on the way out since July (see its `gfxSetStage`).

**The block.** `moveProject` now clears the date when a video leaves a finished stage and
restores the old value if the save fails. The card takes its number from the database view
`bb_person_month` through `BBWORK.fillDone`, the same source as the person view and the
Command Centre, so the three cannot drift apart. The per stage time and the person month
live in `@@BB_WORKTIME_BEGIN@@`, cast from `~/bb-systems/stage-age/`.

**Proven.** A move out of Add to Drive, captured before it reached the database, carried
`completed_at: null`. The cards read 38, 11 and 9 against a view reading 38, 11 and 9, in a
real browser and on the iPhone simulator. Self-test 123 checks, 17 new, all 17 pass.

**Left alone, needs Thulaib.** Five live videos still hold a stale finish date from before
the fix. Nothing on screen reads it any more. Clearing them is a data change.

## L-VID-040 · one failed read on the timer blanked the board · FIXED 2026-10-06

**Symptom.** `fetchAll` awaited twelve reads and assigned `pr.data||[]` to each set.
supabase-js returns `{data:null,error}` and never throws, so the catch never saw a
failed read. One failed `video_projects` read on the 3 minute refresh drew a board with
zero cards and said nothing. `system_bug_log` shows every table failing at once on
28 Sep 17:06, so blips do happen while the app is open.

**The fix.** The four core reads (`video_projects`, `clients`, `team_members`,
`video_stage_history`) are checked. Any error keeps the last copy, skips the render and
logs the table and status with `console.warn`. A refresh somebody asked for also shows
the toast "Could not refresh, showing the last copy". Every side read, the archived list
included, keeps its previous value through `_keep`.

**Proven.** In a real browser with the `video_projects` read stubbed to fail: before,
263 cards fell to 0 with no message; after, 263 stayed, the silent refresh stayed quiet
and the asked for refresh showed the toast. With `video_topics` failing: before 408 fell
to 0, after 408 stayed.

**The rule.** Every read in `fetchAll` goes through an error check. A read that can
fail into an empty list is a read that can erase the screen.

## L-VID-041 · a capped window was read as the whole table · FIXED 2026-10-06

Same class as L-VID-033, in two more places.

**Symptom one.** `video_project_comments` (449 rows) and `video_topics` (408 rows) were
read oldest first with no limit. At the 1000 row server cap the NEWEST rows would have
dropped out with no error. Both are now read newest first with `.limit(1000)` and
reversed, so every renderer still sees oldest first.

**Symptom two.** The detail modal's "Show full stage history" filtered
`DATA.stageHistory`, the newest 1000 rows, which no longer reached the open row of 98
live videos. `openProjectDetail` now fetches the project's own rows and passes them to
`stageTimingSection` and `stageDurationSecs`. The window is only the fallback when that
read fails.

**Proven.** Comments 449 and topics 408 loaded, both oldest first. The oldest live
card (#2) said "full stage history (2)" before and says 30 now. SQL counts 30.

**Left alone.** Past 1000 comments or topics the oldest drop off instead of the newest.
Scoping topics to two months and reading comments per project (the audit's fuller fix)
are not built.

## L-VID-042 · the month a video counts for was set wrong in three places · FIXED 2026-10-06

**Duplicate dropped the month.** `duplicateProject` built the copy without
`target_month` or `target_year`, so a copy counted for no client month (SQL: 5 copies,
3 with no month). It now carries both from the original. Proven: the captured insert
for a copy of #489 carries month 10, year 2026. Before it carried neither.

**A new video always took this year.** `saveProject` used the current year whatever
month was picked, so January work planned in December landed in the past. A month more
than six months behind the current month now means next year. Proven: January picked in
October saves as 2027. Before it saved as 2026.

**The Clients month picker repeated a month.** `new Date()` then `setMonth` on the 29th
to the 31st rolls into the next month. Each option is now built from the 1st of its own
month. Proven with the clock fixed at 31 Oct 2026: before, 12 options with 7 distinct
and October twice; after, 12 distinct.

**Left alone.** 33 archived videos still have no month. Filling them is a data change.

## L-VID-043 · archived videos vanished from Analytics and Drive Links · FIXED 2026-10-06

Same class as L-VID-039: a reader that sees unarchived videos only loses finished work
once it is archived.

**Analytics.** Completed this month, last month and the per person and per client done
counts now run over `allProjects()`. Active counts stay live only. The archived read
gained `title` and `created_at` so turnaround can be timed. Proven: last month read 72
before and 73 after. This month reads 14 both ways because no October video is archived
yet.

**Drive Links.** Every project lookup on the page resolves through `allProjects()`.
Proven: 424 links, rows under "no client" 102 before and 0 after, blank titles 102 before
and 0 after. SQL: 102 of 424 links belong to archived videos. Self-test check N used
`getProject` for its expected count and failed with 44 of 40 after the fix, so it now
resolves the same way.

**Left alone.** Tapping an archived link row still opens nothing, because
`openProjectDetail` looks at live videos only. The Analytics client target still skips
the override table and its stage average read is not paged.

## L-VID-044 · "cards pushed forward" counted creations and send backs · FIXED 2026-10-06

**Symptom.** The Recap column "Moves made, cards pushed forward" counted every history
row. Ushane's 532 in September held 107 card creations and 104 sends back.

**The rule now.** A row counts when it moves the card later than the stage it left.
Changes and Client Changes rank with Editing. Plain STAGES order was not enough:
Changes sits after Team Review on the board, so it counted 74 sends back from Video Head
Review into Changes as forward and 110 fixes sent on from Changes as backward. The read
also fetches the row each card left at the start of the month (entered before, exited
inside) as context, never counted.

**Proven.** September in a real browser against SQL using the same rule: USHANE 532 to
316, SHIARA 113 to 87, TIANA 50 to 29, RAJEEWA 142 to 118. SQL: 316, 87, 29 and 118.

**Left alone.** Creations and sends back are not shown as their own columns.

## L-VID-045 · the self-test never wrote its score down · FIXED 2026-10-06

**Symptom.** `runSelfTest` ended in `console.table`. `bb_harness_runs` held one
video-system row (9 Sep 07:31) against 49 for the SMM Workspace and 20 for the Command
Centre.

**The fix.** Ported `smmWriteHarnessRow` as `vidWriteHarnessRow` and
`vidScheduleHarnessRow`, same columns, called from `onLoginSuccess`. One row per person
per local day. Skipped checks are not failures. Never on localhost, so the headless
runner writes nothing.

**Proven.** Called in a browser with writes captured: one post to `bb_harness_runs`
carrying app video-system, 123 checks and each failure with its detail.

**Still to prove.** A row from a real sign-in on the live site. The check:
`select count(*) from bb_harness_runs where app = 'video-system' and created_at > '2026-10-07';`

## L-VID-046 · login rows carried no member id for the newer editors · FIXED 2026-10-06

**Symptom.** `VIDEO_MEMBER_IDS` names five people, two of whom have left. Login rows for
BAVITH, MATHUSHAN, THARUSHA and the heads went in with a null `team_member_id`.

**The fix.** When the map has no id, `logVideoLogin` takes it from the loaded roster by
name, else reads `team_members` where active and the name matches.

**Proven.** Captured login rows: MATHUSHAN null before and 27 after, THULAIB null before
and 23 after.

**Left alone.** Past rows keep their null id. Filling them is a data change.

## L-VID-047 · symbol glyphs as icons, five more replaced · progress on L-VID-005

The bulk toggle's tick and box are now `vicon('check')` and `vicon('square')`. The
refresh glyph on Time Tracker, Drive Links, Clients and Team is now `vicon('refresh')`.
No refresh icon existed, so its paths were copied unchanged from lucide-static v0.544.0
`refresh-cw`. The buttons gained `aria-label="Refresh"` because the icon is hidden from
screen readers.

**Left alone.** Nine refresh glyphs remain on other buttons, plus the moon, sun and
others. L-VID-005 stays OPEN.

## L-VID-048 · the daily self-test row ran over a half typed form · FIXED 2026-10-07

**Symptom.** The L-VID-045 writer ran `runSelfTest` twenty seconds after sign-in on any
screen 900px or wider. On a phone it ran the first time the app went to the background. The
walk calls `navTo` for every page and `navTo` empties `#modalRoot`. A probe opened New
Project, typed a title and asked for the row: 21 page changes in 4.4 seconds, the form
closed and the title gone. Every page flashed past, admin pages included on an editor's
screen. The day's key was set before the run, so a run that should have waited could not.

**The fix.** `vidHarnessBusy` names the work in hand: a sheet in `#modalRoot`, `#modal2`,
any open overlay, a focused field, typing in `#pageContent` not yet saved, `_pendingOps`
above nought or bulk select. `vidWriteHarnessRow` starts only while the app is hidden and
nothing is in hand. It sets the key only then. On a desk the tab must stay hidden twenty
seconds first. Busy means the listener stays for the next hide.

**Proven.** The reviewer's probe again: 0 page changes, the form still open, the title
kept, no row posted. The schedule path on a non-localhost name with hidden faked: form
open and hidden 21 seconds, 0 page changes and no row. A 3 second look away, nothing. Idle
and hidden 21 seconds, 21 page changes and one `bb_harness_runs` post. Hidden again, no
second post. Phone: a chat draft and bulk select each held it back, the draft kept.

**The rule.** Anything that walks the app's own pages runs only out of sight and only
when nobody has work open. Check before starting and mark the day done only once it
starts.

**Still to prove.** A row from a real hidden tab on the live site, where timers slow down.
The run is short but still not abortable: someone back inside those seconds sees it.

## L-VID-049 · a leaver's PIN still opened the app and the editor gate was a stub · FIXED 2026-10-07

**Decision 105, Thulaib's yes on 7 Oct 2026.** Two faults from the estate audit of the same day.

**1. KAVISH's PIN still worked.** His `team_members` row (21) has been active false since 21
September. His `USERS` line stayed, so he could sign in and read the Weekly Plan, tasks and
chat. The door checked the name and the PIN only. Roster read on 7 Oct for every `USERS`
name: 11 rows, KAVISH the only one inactive. His line is gone. His roster row stays, so his
past work still names him.

**2. The door now asks the roster.** `vidRosterSwitchedOff(u)` reads `team_members` by name.
It refuses only when a row is found and every such row is active false, with "This sign-in is
switched off. Ask Ushane." No row (an admin without one), a failed read or a read slower than
4 seconds lets the PIN decide as before and logs a `console.warn`, so a bad connection never
locks anybody out. A kept session asks the same question before the board opens. The sign-in
screen stays invisible while it asks, so a normal reload shows no flash of it.

**3. The editor gate returned true for every move.** An editor could put their own video
into Add to Drive and skip every review. That stage stamps `completed_at` and counts the video
delivered.
Now an editor moves a video only from an editing stage (`video_shot`,
`cutting_color_grading`, `rendering`, `editing`, `changes`) into `video_head_review`. It also
moves one from `video_head_review` or `changes` back into an editing stage. Every other move is refused
with a toast naming the video head, read from the roster by `videoHeadName()`. Heads and
admins move freely.

**Where it lives.** Inside `moveProject`, through `vidMoveRefusal`, before anything is written
or repainted. This closes the item L-VID-025 left open: drag and drop, the move menu, bulk
move, undo and any caller added later all meet one rule. The callers that can show a sentence
ask first. Inside a bulk run `moveProject` throws, so the runner counts it. The move menu shows
an editor only the moves they may make, plus one line saying who makes the rest.

**What it now refuses that editors did before.** Editor moves in `video_stage_history` over
the last 60 days with a known previous stage: 519. The rule allows 395 and refuses 124. The
largest refused pairs: `changes` to `team_review` 33, `team_review` to `video_head_review` 23,
moves between the editing stages themselves 22. Each is now the video head's move. If one of
them should stay the editor's, widen `editorCanMove` and the H22 table together.

**Proven, REPLAY only, no network** (scratchpad `runners/probe-video-105.mjs`, roster answers
stubbed per case, writes counted by the live guard):

| Case | Seen |
|---|---|
| KAVISH at the door | `User "KAVISH" not found`, not in `USERS` |
| A made up editor, roster says inactive | refused with the sentence, app stays hidden |
| The same, roster read fails (504) | signed in, one `[sign-in]` warning |
| Kept RAJEEWA session, roster says inactive | back at the door with the sentence, session cleared |
| RAJEEWA: Editing to Add to Drive through `moveProject` | refused, 0 writes |
| RAJEEWA: real card 484 dropped on Cutting and Colour | refused, 0 writes |
| RAJEEWA: move menu on a Video Shot card | offers Video Shot and Video Head Review, plus the line naming Ushane |
| RAJEEWA: undo into Add to Drive | blocked with the sentence |
| RAJEEWA: bulk move into Add to Drive | refused, 0 writes |
| RAJEEWA: Editing to Video Head Review | allowed, 2 writes |
| USHANE: Editing to Add to Drive | allowed, 2 writes |

**Six self-test checks (H22, H23):** the allow and refuse table (6 and 6), heads and admins
free on every stage pair, the refusal names the head, the rule sits inside `moveProject`
before it writes, no `USERS` login belongs to an inactive roster row, the door and the kept
session both ask the roster. Replay harness: 131 checks on the phone and 130 on the desk,
1 failure, the baseline one ("Boot: zero console errors", a test browser warning).

**The rule.** A role rule lives in the one writer, never in its callers. A sign-in asks the
roster, because a `USERS` line is the thing nobody remembers on the day somebody leaves.

## L-VID-050 · an editor could not undo their own move and a refused undo hid every older one · FIXED 2026-10-07

**Found by the independent review of decision 105 the same day.** The gate in L-VID-049 lets
an editor move a video from Changes into Video Shot, Cutting and Colour, Rendering or Editing.
It refuses the reverse of each. Undo asks the same gate, so an editor could make any of those
four moves and could not take it back. `bbuUndo` returned on the refusal before it popped the
entry. The refused entry stayed on top of the stack and every older undo in the session sat
behind it. Before L-VID-049 the gate was a stub, so every undo went through.

**The fix.** `bbuRecord` stamps each entry with `by`, the person signed in.
`bbuOwnReverse(e, i, p)` allows the exact reverse of a move when the entry is theirs, the card
still sits where they put it and the gate allows the move they made. `bbuBlocked` lets those
items through and `moveProject` gives the same answer through `BBU.undoing`, so the one writer
still decides. Any other undo the gate refuses leaves the stack with its sentence, so the
older entries stay reachable. The gate itself is unchanged: an editor moving a video from
Editing to Changes directly is still refused.

**Proven offline, no network** (scratchpad `rev105fix-undo-proof.js` lifts the real gate, undo
and `moveProject` code and counts writes on a stub):

| Case | Before (93affcf) | After |
|---|---|---|
| Every allowed editor move, undone at once by the same editor | 10 of 14, four stuck | 14 of 14 |
| A refused undo (the head moved the card on), then Undo again | stack stays at 2, the older move never reached | refused entry gone, older move undone, stack 0 |
| Another editor signed in on the same tab presses Undo | refused, entry stays on top | refused, 0 writes, entry gone |
| An editor moves a video from Editing to Changes directly | refused, 0 writes | refused, 0 writes |

One self-test check added to H22: an editor takes back their own Changes to Editing move,
while a colleague's entry and a card moved on since stay refused. Replay harness: 132 checks on
the phone and 131 on the desk, 1 failure, the baseline one ("Boot: zero console errors", a
test browser warning).

**The second fault: a comma check run line by line.** A comment in `bulkMoveProjects` ended
one line with "today," and began the next with "but". The house style check passed every
added line on its own and failed the same lines as one block. Run `house_style.py` on the
added lines as ONE file. A comma that ends one line before a conjunction that starts the next
is invisible to a check that reads one line at a time.

**Still Thulaib's call.** Whether an editor should move a video from an editing stage into
Changes at all. If yes, widen `editorCanMove` and the H22 table together.

**The rule.** Undoing your own allowed move is always possible. A refused undo leaves the
stack, because kept on top it buries every older one.

## L-VID-051 · the sign-in roster warning failed the self-test boot check · FIXED 2026-10-07

**Found by the independent review of decision 105 the same day.** L-VID-049 added four
`console.warn` lines to `vidRosterSwitchedOff`: one when the roster read takes over 4 seconds
and three when it fails. They are wanted, decision 105 asks for them. The boot capture at the
top of the file records every `console.warn` in `window.__ST_LOG`. Only window `error` and
`unhandledrejection` events went through `isNetworkBlip`. The check "Boot: zero console errors
since load" fails on any entry and `vidWriteHarnessRow` sends the failed names to
`bb_harness_runs`. So in a real browser a slow or failed roster read at the door turned the
daily row red, which is the crying wolf the file header forbids. The replay runner showed it on
every run (phone 132 checks and desk 131, 1 failure each). L-VID-050 called that failure the
baseline test browser warning. It was not: it was this fault.

**The fix.** The capture skips a `console.warn` whose text starts with `[sign-in]`. The
warning still reaches the console. A `console.error` is never skipped this way, so a real
fault on the sign-in path still fails the check.

**Proven in replay, no network:**

| Run | Before (755d810) | After |
|---|---|---|
| Phone | 132 checks, 1 failed (the `[sign-in]` warning) | 132 checks, 1 failed (the test browser blocking the service worker) |
| Desk | 131 checks, 1 failed (the same) | 131 checks, 1 failed (the same test browser warning) |

An offline check of the capture itself: of five messages all five reached the console and
two entered the self-test log (a `[sign-in]` error and an unrelated warning). Both roster
warnings and the harness's own output stayed out. The roster warning had been the first
entry in the log, so it also hid the true baseline failure behind it.

**The rule.** A note the app writes on purpose when it falls back safely is not a fault. Give
it a prefix and keep that prefix out of the self-test log. Otherwise the daily row reports the
connection and not the app. Read a replay failure before calling it baseline.

## L-VID-052 · a refused history insert was ignored, so a raced move lost its history line · FIXED 2026-10-07

**Found by the review of DBG-003 the same day.** This morning the unique index
`video_stage_history_one_open` started allowing one open history row per video. `moveProject`
closed the open row and then inserted the new one without reading the insert's error. When two
moves of one card raced, the database refused the second insert with 23505 while the move
itself saved, so the card sat in its new stage with no history line for it. The Time Tracker,
the weekly report and the stall agents read that history. The create and duplicate doors
ignored the same error.

**The fix.** Every insert into `video_stage_history` goes through `vshInsert(pid, stage)`:
`moveProject` (which carries drag and drop, the move menu, bulk move, undo and the Edit save),
`duplicateProject` and the create path of `saveProject`. On 23505 it closes every open row for
that video again (exited_at now, with the duration, only rows still open) and tries the insert
once more. If that fails too or the first error is anything else, the move stands, the console
gets a warning that starts with `[history]` and the quiet info toast says the history line was
not saved. The toast shows at most once every 3 seconds so a bulk run cannot stack them. The
helper never throws, so a lost history line cannot undo a move that saved. The warning is
deliberately not on the `[sign-in]` skip list: a missing history row is a real loss and the
self-test boot check should say so.

**Proven in replay, no network** (`runners/probe-video-dbg003.mjs`, history answers stubbed):

| Case | Inserts sent | Move | Warning and toast |
|---|---|---|---|
| Normal, 201 | 1 | saved | none |
| 23505 then 201 | 2, with a fresh open row read and a close between them | saved | none |
| 23505 twice | 2 | saved | both |
| 42501 | 1, no retry | saved | both |
| Bulk move, 23505 then 201 | 2 | saved | none |
| `vshInsert` alone (create door), 23505 then 201 | 2, returned true | not a move | none |

The replay runner is unchanged: phone 132 checks and desk 131, 1 failure each (the test browser
blocking the service worker), the same as before the change.

**The rule.** An insert whose error nobody reads is a write nobody checked. When a constraint
can refuse a row the app is about to write, read the error, name the code and decide on purpose
what the user sees.

## L-VID-053 · the history toast said the card was saved before the card was written · FIXED 2026-10-07

**Found by the independent review of the L-VID-052 fix the same day.** `moveProject` inserts the
history line first and updates `video_projects` second. L-VID-052 put the toast "History line not
saved. The card itself is saved." inside `vshInsert`, so it fired before the card update had even
been sent. When both writes fail, which is exactly the 522 outage of 7 Oct or a dropped network,
the user read "The card itself is saved" and then "Move failed" while the card went back to its
old stage. A bulk move did the same and then said "0 projects, 1 failed". The old code only said
"Move failed", so the false claim was new.

**The fix.** The toast lives in `vshWarnToast()` (same text, same once every 3 seconds).
`vshInsert(pid, stage, quiet)` still warns in the console every time. It skips the toast when
`quiet` is set. `moveProject` passes `quiet`, keeps the result as `histOk` and calls
`vshWarnToast()` only after the `video_projects` update has come back without an error, so the
sentence is true when it shows. The create and duplicate doors keep the toast inside `vshInsert`:
their card insert has already succeeded when they call it.

**Proven in replay, no network** (`runners/probe-fix-video-l053.mjs`, the review probe plus two
cases, history and card answers stubbed):

| Case | Card after | Toasts |
|---|---|---|
| Single move, history and card both 522 | back to editing | Move failed |
| Single move, network dropped | back to editing | Move failed |
| Single move, history 522, card saves | Video Head Review | Moved to Video Head Review, then the history toast |
| Bulk move of card 485, both 522 | stays in changes | the progress toast, then 0 projects 1 failed |
| Bulk move of card 485, history 522, card saves | saved | the progress toast, the history toast, then 1 project |
| `vshInsert` alone (create door), history 522 | not a move, returned false | the history toast |

The `[history]` console warning still fires in every failing case. Guard PASS. The replay runner is
unchanged: phone 132 checks and desk 131, 1 failure each (the test browser blocking the service
worker).

**The rule.** A message that says something saved belongs after the line that saves it. A helper
that runs halfway through a sequence of writes cannot speak for the writes that come after it, so
it reports to its caller and the caller tells the user.

## L-VID-054 · a same-target race closed the right history row and opened a copy of it · FIXED 2026-10-07

**Found by the second independent review of the L-VID-052 fix the same day.** When two clients
move one card into the SAME stage at the same moment, the first one opens the history row for
that stage. The second client's insert gets 23505. L-VID-052 then closed every open row and
inserted again, so it closed the racer's correct row about 0 seconds after it opened and wrote a
second row for the same stage: a self-transition pair (X then X). That is the pollution
`moveProject`'s own guard at the top stops (the 11 team_review to team_review rows), and it feeds
the Time Tracker and the stall agents. A race into client_changes also added one false revision
round to the Revision Overload card, which counts client_changes rows per video with a threshold
of 3 or more. Before L-VID-052 the refused insert was simply dropped and the racer's single row
was correct. The forward move counts in the monthly report were not affected: they rank the
stages and ignore X to X.

**The fix.** After a 23505 `vshInsert` reads the open rows first through `vshOpenRows(pid)`,
which now selects `stage` as well. If exactly one row is open and its stage is the stage being
written, the history already holds that line: it returns true with no close and no retry.
Otherwise it closes those rows through `vshCloseOpen(rows)` and tries once more, as before. No
database change.

**Proven in replay, no network.** `runners/probe-video-dbg003.mjs` gained two cases (7 and 8) and
a per case stage for each open row read. The reviewer's `runners/rv2-probe-video-sametarget.mjs`
was run again after the fix.

| Case | Before the fix | After the fix |
|---|---|---|
| 7, moveProject, open row after 23505 is video_head_review | closed it, second insert 201 | no close, no second insert, card update sent |
| 8, create door alone, open row after 23505 is video_shot | closed it, second insert 201 | returned true, one insert only |
| Reviewer case A, same target | closed 910002, second insert 201 | GET open then the card update, nothing else |
| Cases 1 to 6 and reviewer case B (different stage) | close and retry | unchanged |

No `[history]` warning and no history toast in cases 7 and 8. Guard PASS. The replay runner is
unchanged: phone 132 checks and desk 131, 1 failure each (the test browser blocking the service
worker).

**The rule.** A retry after a uniqueness refusal reads what won first. If the row that is already
there is the row you were about to write, the job is done; closing it to write your own copy turns
one correct line into two.

---

## L-VID-055 · every tick on a client's topics threw the sheet back to the top

**Reported 12 October 2026** by the video head through Thulaib, with a second
ask: remove Cut from the topic ticks.

**Root cause, reproduced.** Every tap on a topic, every Add, every Delete and
every quarter switch called `openClientDetail`, which rebuilds the whole client
sheet with `innerHTML`. A rebuilt sheet starts at the top. Scrolled 1,850px down
to a topic, one tap, scroll position 0. On a phone the topics sit below the
month strip and the quarter plan, so every single tick meant scrolling back down.
The tap also waited for the database before the screen changed at all.

**The block.** `redrawClientDetail(cid)` keeps the sheet's scroll position and
the topic grid's sideways scroll through the rebuild. All five redraws inside an
open sheet go through it. The tick now changes at the tap and the save follows;
a refused save puts the tick back and says so.

**Cut removed.** The tick cycles To shoot, Shot, Edited. The Pipeline's Cutting
and Colour stage already shows the cutting queue. A topic ticked Cut only
ever went stale (L-VID-037). The 12 topics still at Cut were moved to Shot, which
is what they were: filmed and not yet edited. Their ids, so the move can be
undone: 584, 586, 585, 489, 484, 487, 488, 493, 494, 496, 498, 574. Any leftover
Cut row reads as Shot and moves on to Edited.

**Proven.** Three taps in a row held at 2,683px. At 375px a refused save left the
tick, the data and the scroll position where they were. Two checks; with the old
function put back, both fail (Cut appears in the cycle; 3,722px became 0). 132
checks, 0 failed, on a clean load at phone width.

**Found on the way.** Anonymous edits to `system_bug_log` are now refused (401),
which closes the hole recorded in L-VID-034. A localhost test row still reaches
the log, because the 9 September bug catcher branch was never merged.

---

## L-VID-056 · a tick on one device erased what another device had done

**Asked 15 October 2026** through the estate handover for L-ESTATE-TWO-DEVICES
(read that entry first). That day the SMM Workspace erased an SMM's meal ticks
the same way and showed her missing work she did.

**Root cause, one shape in six places here.** The screen read a record once,
kept a copy and saved the WHOLE copy back, so it was only right on the device
that last read it.

| Where | What it wrote |
|---|---|
| `toggleUshanePillar` | the whole day of pillars, built from `_pillarCache` |
| `wpSaveCellRaw` (tick, part count, move a line) | the whole plan cell, from `_wpCells` |
| `wpCellSave` (the typed editor) | the whole cell, over whatever was stored |
| `wpCellClear` | deleted the day, whatever it held by then |
| `wpCarryAct` (Move, Done, Drop on last week) | last week's row as this panel loaded it |

**The block.** Pillars: note the one value wanted, read the row FRESH, set only
that key, write; if the fresh read fails nothing is written. Plan cells: re-read
the cell first and refuse when the stored text is not what this screen loaded,
then refresh and say so. The typed editor keeps the person's text, shows what is
stored now and saves on a second, deliberate press. Moving a line checks BOTH
days before writing either, so a refusal halfway can never leave the line on two
days. A screen that has sat open re-reads the plan and the pillars when it comes
back on screen, never while a sheet is open.

**Proven both ways on probe rows** (week 2031-01-06, deleted after, 0 left):
the old plan write stored "[x] 1 CF / 2 HD" and lost device B's "3 NEW"; the new
one refused, refreshed and on the second tap stored all three lines. The old
pillar write stored team and shoot and lost the laptop's folder tick; the new one
kept all three. The Command Centre's `pillars` row was protected during the probe
and untouched (last written 7 Oct). Two functional checks, both fail with the old
functions put back. 135 checks, 0 failed, 0 could not run.

**Not automatable in guard.py**, as the estate entry says. Read L-ESTATE-TWO-DEVICES
before writing any save.

---

## L-VID-057 · a column lock on clients emptied every board while nothing said so

**Reported 15 October 2026** by Thulaib: "the video system is down". Signed in
on the live site it loaded 0 videos, 0 clients, 0 people.

**Root cause, proven.** That day the client fee (`mrr`) and `contact` were
locked away from the public key, column by column, which is right. `fetchAll`
read clients with `select('*')`, which asks for those columns too, so Postgres
refused the WHOLE request with 42501. A refused core read keeps the last copy;
on a fresh load there is no last copy, so the board stayed empty. Tested as the
public key: `select=id,name` 200, `select=*` 401, `select=mrr` 401. Every other
table this app reads has no locked column.

**Why nobody was told.** The refusal went only to the browser console. The
Sentinel's health check asked for `select=id`, which still worked, so the
watchdog reported clients healthy under an empty board.

**The block.** `CLIENT_COLS` names every clients column this app may read.
fetchAll uses it; the app never used `mrr` or `contact`. A refused core read now
goes through `bbReportDbError` to the bug log, the red bar and the hourly triage.
The Sentinel asks for the same columns the app does. Two checks: every core read
the app makes is allowed (a locked column in the list is refused 42501, so it
fails), and clients is never read with `*` again. The CC anon-read landmine,
one level finer: a table can be readable and still refuse the query you send.

**Also in the log that morning, not this fault:** 16 `network` rows from
BAVITH at 10:20 Colombo, one per table, a dropped connection on his side. No
other app logged anything then and the team moved 9 cards afterwards. One blip
still writes one row per table because the 9 September bug catcher branch is
unmerged (bb_pending 290).

136 checks, 0 failed; 284 videos, 30 clients and 24 people load in 1.3 seconds.

## The PINs left the page; the server checks them · 2026-10-19 (decision 521, from the ChatGPT and Gemini review of Booster)
Every PIN sat in this public page, and Booster's team door had just started trusting the same PINs, so anyone who read the source
could open both as anyone. Now: no PIN in the file (the self-test fails on one), sign-in asks `app_pin_login` (row locked while
checking, five wrong tries lock 15 minutes), a 12 hour pass in sessionStorage, a reload restores only through `app_session_check`,
sign out calls `app_session_end`. EVERY person got a NEW PIN (the old ones are in git history), handed out in person from a
private sheet. Forgotten PIN: `select public.app_pin_set('video','NAME','new pin');` in the Supabase SQL editor. Check:
`node ~/bb-systems/app-pin/checks/pin-door.check.mjs video` (database faked). Mould: ~/bb-systems/app-pin/. The data tables stay
open to the public key; only the role floor closes them.

## L-VID-058 · a replaced link came back · 30 Oct 2026
**What the team saw.** "Once they add a link, the old link comes back." RAJEEWA swaps a final cut by deleting the old
link and adding the new one (server logs: 9 swaps on 29 and 30 Oct, every delete answered 204, every old row gone).
The database was right the whole time. The screens were not.

**Four faults, all proven in a browser on the old code.**
1. The video detail drew links from memory, up to 3 minutes old (longer on a hidden tab). A link someone else replaced
   showed the old one.
2. Two refreshes can be in flight at once: the 3 minute timer or the return to the tab (the editor copying the link
   from Drive) starts a silent one, then the save starts another. Whichever answered LAST won, so an older answer put
   the deleted link back. The walk reproduced exactly this.
3. Add Link had no guard, so a double tap saved the link twice.
4. `select('*')` on the links table stops at 1000 rows. 537 on 30 Oct, about 250 a month: links would have started
   vanishing in December.
The Command Centre added two of its own: the 4 minute refresh served its 8 minute read cache (the replaced link stayed
old for up to 8 minutes for Thulaib and Shiara), and a refused delete vanished from the screen and came back on load.

**The block.** Every open of a video reads its links fresh (both apps). fetchAll numbers each refresh; an answer older
than the one already shown is thrown away, and `_linksGen` stops any refresh that began before a link write or a fresh
read from writing its older list. Link writes hold `_pendingOps`. Add Link disables while saving and wants a full
https link. A delete says when it removed nothing. Links are read in pages of 1000. The Command Centre clears its cache
for the four video tables before every board refresh and only drops a link after the server confirms the delete.
Automated by `~/bb-systems/qa/walk-links.mjs`: 2 of 10 on the old code (every fault check red), 10 of 10 after.

**Rule.** Any list that two refreshes can write must keep the newest STARTED answer, never the last ARRIVED one. A
detail view that people act on reads its own rows fresh. A read cache never serves a page that shows another app's
writes.

## L-VID-059 · The team chat frame wore its own colours (30 Oct 2026)

**What broke.** The Team Chat page framed Booster's team chat in a dark page with fixed colours, whatever the Video System
was set to. Thulaib: "The UI UX is so bad... I want it to be like the client one." The frame also painted #09090b behind a
light app while loading.

**The block.** `vteamSrc(host, vid, theme)` adds `&theme=light|dark` (only those two words, before the `#video=` hash) and
`renderTeamChat` passes `vteamTheme()`. `applyTheme` posts `{type:'bb-theme', theme}` to the open frame at the frame's own
origin, so a switch is followed with no reload (a reload would lose a half typed message). The chat page only accepts that
message from its parent window and only light or dark. The frame background is `var(--bg)`. Self-test H24 has a row for
the theme argument; Booster's `scripts/walk-team.mjs` section 13 checks the frame follows a switch and ignores anything else.

**Rule.** A page shown inside another system takes that system's light or dark from it, at load and on every switch.

## L-VID-060 · Only Ushane ticks his own Daily Pillars (30 Oct 2026)

**What broke.** The Daily Pillars card shows for every admin (Thulaib, Shiara, the SMMs) and the video head, and any of
them could tick or Reset Ushane's pillars. Thulaib: "they can see if he has ticked it or not". The ticks are Ushane's own
report on his day, so a tap from anyone else wrote a false one.

**The block.** `canTickPillars()` is `isVideoHead()`. `toggleUshanePillar` and `resetUshanePillars` return at once for
anyone else, and `ushaneDailyPillarsHtml` gives them no `data-ushane-pillar`, no Reset and a "View only" label. Self-test
row "Pillars: an admin sees the ticks but a tap or Reset writes nothing"; walk `~/bb-systems/qa/walk-pillars.mjs` 9 of 9
on the new code, 5 of 9 on the old (the admin checks fail there, as they must).

**Rule.** A record that is one person's own report is written by that person only; everyone else gets a read.

## L-VID-061 · The Team Chat frame on a phone: no gap, no pill, no version tag (31 Oct 2026)

**What broke.** On Thulaib's iPhone the Team Chat page showed a big blank band above "October video 3", the "Alerts off,
tap to turn on" pill sat over the chat and stayed after a tap and the "v23" version tag sat next to the mic. Three
causes. iOS hands the whole screen's safe area insets to the framed page, so Booster padded for the island a second time.
The frame was pinned top and bottom with `height:auto`, and iOS WebKit gives such a frame its default 150 px height. The
push pill and the version marker are fixed to the bottom corners of the Video System, which is where the chat box lives.

**The block.** On phones `.vteam-frame` is fixed with an explicit height, `calc(100dvh - var(--vteam-top))`, never top
plus bottom. `vteamFit()` measures the top bar and sets `--vteam-top` on load, resize and orientation change.
`body:has(#vteamFrame)` hides `#bbpush-pill` and `.version-marker`. The push block (canon
`~/bb-systems/push/client/bb-push-block.CANON.html`) hides the pill for the session once tapped. Booster's page sets
`html.embed{--sat:0px}` and `body{padding-bottom:0}`; its walk section 15 checks E1 (the inset rule) and E2 (the page is
no taller than the frame). Seen on the iPhone 17 Simulator through a test page that copies the VS top bar.

**Rule.** A framed page on a phone gets an explicit height and its own insets set to zero; nothing fixed to a corner may
sit over a chat box.

## L-VID-062 · The keyboard must not move the screen (1 Nov 2026)

**What broke.** On the iPhone, tapping the Team Chat box slid the whole page up: the top bar and the chat's own header
left the screen, then dropped back. Closing the keyboard left the box hanging in mid air for about 0.4 s. Two causes.
Safari pans the page to show a focused box before any script hears about it (the scroll event arrives about 85 ms after
the pan, so no script can undo it in time). And Safari reports the closed keyboard late through `visualViewport`.

**The block.** Booster makes its box see-through for the one frame it takes focus inside the Video System, so Safari has
nothing to pan to. Here the keyboard only makes the frame shorter (`vv-on`, `--vv-h`), like WhatsApp. The chat sends
`bb-team-kb {open:false}` the moment its box lets go; `vteamKbNote()` accepts that note only from the chat frame, and the
frame gets its full height back at once while Safari's late figures are ignored for 1.2 s. Measured on the iPhone 17
Simulator by video: the header stayed at 126 points on every frame, and the box drops within about 50 ms of the keyboard
closing (it was 380 ms). Self-test row "only the chat frame can say the keyboard has closed" fails by name when the
guard is loosened. Booster's walk section 17 checks O10 and O11.

**Rule.** On a phone the keyboard shrinks the chat, it never moves the screen. Only a note from the chat frame changes
the frame.

## L-VID-066 · Team Score: a reason on every send back, stars on the pass, a deadline on every video (6 Nov 2026)
**What changed (bb_pending 1440).** Every move into Changes asks "Why is it going back?" (3+ characters) and every pass out of Video Head Review asks for 1 to 5 stars, before anything is written; the answer goes to `bb_review_events` AFTER the card and the stage log. The deadline is required, suggested 3 working days after the first entry into Editing, and a move into Editing with no deadline gets one in the same card write. **Lesson.** A sheet that opens over another sheet broke Back: BBF gave the first open overlay the Back press and kept one history entry for all, so Back closed the form under the reason sheet and a second Back left the app. BBF now treats the LAST open overlay as the top and keeps one history entry per open overlay. **Rule.** Any prompt that can open over a form needs its own history entry; test Back once AND twice with the form underneath. Walk: `~/bb-systems/team-score/checks/walk-video-review.mjs` (77 of 77 at 1440 and 390; the old copy fails).

## L-VID-067 · My score: each person's own Team Score week (6 Nov 2026, bb_pending 1440)
**What changed.** Page `my_score` ("My score", WORKSPACE, in PAGES_FULL and PAGES_EDITOR) shows the signed-in editor's OWN week only,
heads included, with the Command Centre's drill-down and week picker. Video shows its counts and "Score starts when deadlines exist"
until deadlines are set. The block sits at the END of this file between `@@BB_MYSCORE_CFG@@` and `@@BB_MYSCORE_END@@` (marker
MYSCORE-1), written ONLY by `python3 ~/bb-systems/team-score/my-score/install.py`; `team-score/engine.js` and `ts-adapter.js` are
byte copies, never edited. **Lesson.** `DATA` and `currentUser` are `let`, so they are not on `window`: MS_APP reads them with
`typeof`. A data refresh re-runs `renderPage()`, so `renderMyScore` leaves an open My score alone (`#ms-body` already there) or the
picker would jump back to this week. **Rule.** Test pages that write on session restore (`team_login_logs`) with every non-GET
answered in the browser. Checks: `myscore-recount.mjs` and `myscore-click.mjs --only v` in `~/bb-systems/team-score/checks/`.

## L-VID-068 · Ushane's trims: no stars to Team Review, no reason box, Drive Links lists videos not links (9 Nov 2026)
**What changed (asked by Ushane).** Video Head Review to Team Review is a routine hand-over again, so it asks for nothing; the stars sheet stays on the real pass out of Video Head Review (COO Check and beyond). Every move into Changes asks for nothing: the reason sheet and its machinery (`TS_SEND_BACK_FROM`, `TS_CLIENT_FROM`, `tsChangeKind`, `tsAskReason`) are gone, single and bulk. Reports still count send-backs from the STAGE HISTORY and read "No reason recorded"; quality reads "no stars given yet" until a pass through COO Check happens. **The Drive Links fault.** The page listed LINK rows ordered by link date, so a video moved into Client Review with no link yet never appeared and old linked videos sank it. Videos 623 and 624 sat in Client Review from 8 Nov, invisible. Now a stage section lists the VIDEOS in that stage, newest move first, each with its links or one muted "No final video link yet" row; the chips count videos, not links. **Rule.** A section named after a stage lists what is IN the stage, not what has paperwork. Walk: `~/bb-systems/team-score/checks/walk-video-review.mjs` (73 of 73 at 1440 and 390).

## L-VID-071 · The change tick gate: a named list on the way back, read then ticked before the pass (30 Nov 2026)
**What changed (asked by Thulaib, bb_pending 2434).** Changes on a video are now separate NAMED rows in `video_changes`, not one blob. The move into Changes or Client Changes asks for the list, so it can never be missing. The panel is the FIRST thing in the video's own sheet: the rows cannot be ticked until the head presses "I have read these 3", which writes his name and the minute on every row of the round. He watches the video, ticks each change by its name. Only when every one is ticked does the move OUT of Video Head Review go through. Until then the board says in a sentence what is holding it, for example "1 of 3 changes is still open on this video."
**The L-VID-068 tension and how Thulaib settled it.** L-VID-068 deleted the reason box from every move into Changes: Ushane asked for it and the whole reason sheet went, single and bulk. This asks for something on that very move again. Thulaib was given the price before he answered, about two taps plus three short lines where today it is one tap. He chose "the fastest one". So the reason sheet does NOT come back: no reason per change, no stars, no severity, no dropdowns, no who-it-is-for. Three empty lines, type a name, press Enter and the next opens. What comes back is NAMES and nothing else, because a name is the only thing that can be ticked off one at a time and ticking them off one at a time is the whole ask. A reason cannot be ticked. He also settled that whoever sends the video back types the list, SM, editor or head alike, since a list typed afterwards can be missing and a missing list is a gate standing open.
**Lesson.** The gate's own safety rule nearly turned on the team. A failed read refuses the pass, which is right. A table that does not exist fails every read. Schema is Thulaib's approval and never automatic, so the block ships before the migration runs. Without a stand-down every video sitting in Video Head Review would have been stuck on the morning this shipped. A missing table is NOT a failed read: it is a system that does not have the feature yet, so there is no panel, no capture sheet and no refusal. The board is exactly as it was. It is told apart by the Postgres code `42P01` and the PostgREST code `PGRST205`, caught at the boot probe and again in every read and the insert, so a click that beats the probe is caught too.
**Lesson, the check.** The judge said "81 checks passed" on a copy of the parts whose gate had been broken on purpose, because the parts folder was hardcoded and it had never opened that copy. A check that cannot be proved able to fail is worse than no check at all. It now takes the folder as an argument and is proved able to fail three ways in `RECIPE.md` section 4.
**Lesson, two found after the ship.** Going round the login screen is NOT enough to keep test data out of `team_login_logs`: the app writes a row on session restore as well, so one ZZTEST row was filed on 30 November and had to be deleted by id. Count that table before and after every walk. And the prior-art gate asked the app's source and the module registry but never the live DATABASE: BB Team Chat's `tc_change_items` was already created in live with `text`, `ticked_by` and `ticked_at`, holding zero rows and referenced by this app zero times. Whether `video_changes` is a second table or this build moves onto `tc_change_items` is Thulaib's decision and the migration is unrun, so nothing has to be undone. The two choices with the cost of each are in `~/bb-systems/video-change-gate/PRIOR-ART.md`.
**Rule.** The gate lives inside `moveProject` and nowhere else, as decision 105 of 7 October 2026 requires, so drag and drop, the move menu, bulk move, undo and any caller added later all meet it. It is a wrapper at the foot of the script, `vcgMoveGated`, with a pointer comment inside `moveProject` saying so. Numbers L-VID-069 and L-VID-070 are on branch `due-date-required` and not yet on main, which is why this file jumps from 068 to 071. Source: `~/bb-systems/video-change-gate`. Judge: `node checks/parts-test.mjs` (81 of 81). The table migration is `migrations/2026-11-30_video_changes_ARM.sql` and is UNRUN.

## L-VID-072 · The chip on the board card: the count without a second rhythm (30 Nov 2026)
**What changed (asked by Thulaib, bb_pending 2444, his word "build it").** Every board card whose video carries open changes now wears a small chip: amber "3 changes to read" until the head has pressed the read button, then the quiet "2 changes open" counting down as he ticks. Nothing at all once the latest round is finished. The long sentence is in its `title`. There is nothing to press on it: the card opens the video and the video opens the panel, exactly as before.
**Why it was left out of build 1 and what answered it.** Decision B4 said a chip needs a count for EVERY card, which is a second data path kept fresh beside the per video fresh read the gate already makes. Thulaib read that and answered it with one rule: do not put the board on a timer that hammers the database. The honest answer is that the chip is a second READ but not a second RHYTHM. `vcgChipRefresh()` is called from inside `fetchAll()`, the board's own read. Nowhere else. So it reads when the board reads, every three minutes. It sleeps whenever the tab is hidden because `fetchAll` already skips a hidden tab. It asks for the work the team still owes, `video_changes` where `done` is false, then the rounds of just those videos in blocks of 200 ids. Never the history of the table. Rejected: `setInterval`, still beating at 2am on sixteen open laptops. Rejected: a realtime subscription, a socket held open all day for a number that changes a few times a week.
**Lesson, the one that cost the time.** The chip did not appear after a capture and move. Nothing was wrong with the read or the paint: the move WRITES the rows, then `_vcgInnerMove` repaints the board from the cache it already had. The fresh read landed after that paint. A paint that happens before the read it needs is not a bug in either half. `renderPipeline` is now wrapped at the foot of the block the same way `moveProject` is, so the chips repaint the moment any render finishes, whichever of the two lands first. **Rule.** Anything painted from data the board does not know it has must be repainted after EVERY render, not only after its own read. The board's `_renderSignature()` is the proof: it knows nothing about change rows, so a silent re-render would drop the chip and a forced one would cost a redraw of 468 cards.
**Lesson, the count stays honest.** The chip's number comes out of `vcgState(rows)`, the same pure function the panel and the refusal already use. A chip that says two while the refusal says three would teach the team to distrust both. One function, one answer, three places that print it. The judge holds it by name: "the chip and the refusal agree".
**Rule.** The chip is a signpost and the gate is what refuses. A failed chip read leaves the chips exactly as they were and changes nothing about the move, because the gate still reads fresh for itself at the moment of the move. A stale chip can never let a video through. Source: `~/bb-systems/video-change-gate` (decision B16). Judge: `node checks/parts-test.mjs` (95 of 95, proved able to fail four ways). Walked at 1440, 768, 390 and 375 against stand in video 707, which was deleted afterwards.

## L-VID-073 · A recipe line nobody ran is a lie the next build pays for (30 Nov 2026)
**What happened.** Build 1's `RECIPE.md` told the next sitting to go round the login screen with `document.querySelector('#login')?.classList.add('gone')` and warned that `body:has(#login:not(.gone)) .main{visibility:hidden}` is why a panel can look missing. None of it exists in this app. There is no `#login`, no `.gone` class and no `:has()` rule. The door is `#loginScreen`, the board is `#app` and both are switched by the plain `hidden` property. The line read as a hard won landmine, so it was trusted. Half an hour went on a blank board before the app's own sign in at line 1885 was read.
**And the login row has a second source nobody had named.** L-VID-071 said the app writes `team_login_logs` "on session restore". It does not. `bootApp()` adds a `visibilitychange` listener that calls `logVideoLogin(currentUser)` every time the tab is fronted, so two ZZTEST rows were filed on 30 November by tab switches minutes after a walk that never touched the login door and never called `logVideoLogin`. `logVideoLogin` returns at once if `localStorage` already holds `bb_video_login_<NAME>_<today>`, so the fix is one line before `bootApp`.
**Rule.** A command written into a RECIPE is written down from a terminal or a console where it was just run, pasted back from what was really typed, never from memory of how the app is probably built. The bypass that is now in the recipe, proved on 30 November to leave `team_login_logs` at zero through a hide and front cycle: `currentUser = { name:'ZZTEST', role:'video_head' }; localStorage.setItem('bb_video_login_ZZTEST_' + localDateStr(), '1'); document.getElementById('loginScreen').hidden = true; document.getElementById('app').hidden = false; bootApp();` Never `logVideoLogin(u)` and never a write to `sessionStorage`. Count the table at the end of the walk anyway.

## L-VID-074 · The change tick gate is stood down on the board, on his word (2 Dec 2026)

**What happened.** The gate of L-VID-071 was built inert, waiting on a table. The table `video_changes` was then created, so the gate came alive on the next page load with nothing deployed and nobody told: Ushane met a three line sheet on every move into Changes, a tick list in the video sheet and a refusal out of Video Head Review. Thulaib, 2 December: remove the three checks when Ushane moves a tile, stop the ticks on the tile, keep ticking in the video's own chat only.

**Rule.** `var VCG_OFF = true;` and `vcgProbe` returns at once, so the page never asks the database and never switches the gate on. This is the same state the board ran in while the table did not exist. The table and its rows are untouched. Do not set `VCG_OFF` back to `null` or `false` without his word. Ticking changes in the per video chat is a separate build inside Booster Team Chat and is NOT in this file.

**Lesson.** A feature that wakes itself the day a table appears has no launch day, so nobody is told. Anything armed by the database needs a written "it is now on" step with a named person told, or it must be switched on by a deploy.

**Proof, seen 2 Dec.** Same video (673, in Changes) opened as USHANE on the old page and the fixed page: old page 1 chip, the read button, a move asks for lines, the pass is gated, 4 requests to `video_changes`; fixed page 0 chips, no button, no ask, no gate, 0 requests, no page errors.

## L-VID-075 · A client's tasks were only behind a dropdown, never on the client (2 Dec 2026)

**What happened.** Thulaib: Nirvana sees no tasks on the task book per client, and everyone must see them. The data and the Tasks page were sound (160 open client tasks read by every head seat), but the only way to a client's tasks was a dropdown on the Tasks page, and the client's own page held none. A person who opened a client saw no tasks and fairly said there were none.

**Rule.** The same rows in `DATA.tasks` are shown twice more, with no second read: `vsClientStrip` puts every client with its open and late count above the Tasks list (press to filter, press again to clear) and `vsClientTasksSection` puts a Tasks section at the top of the client page with a tick and a jump to the Tasks page. An editor still sees only their own rows, the rule `renderTasks` already keeps. A tick goes through `vsTickTask`, the one writer.

**Lesson.** "It is on another page behind a filter" is not the same as "they can see it". When a person says a thing is missing, open the screen they would open first, not the screen the data lives on.

**Proof, seen 2 Dec.** NIRVANA and USHANE, 1440 and 390 wide, writes held back: 24 chips adding to 160, the same as the data; first chip 17 gives 17 rows, second press clears; BELLVANTAGE page shows 10 open, 7 late, 10 rows; a tick sends one PATCH to `tasks`; the jump lands on Tasks filtered to that client with 10 rows; no page errors, no sideways scroll on the phone.

## L-VID-076 · An answer on a pillar threw the page 950px up the screen (16 Dec 2026)

**What happened.** The seven daily pillars got Done and Not done, with a reason. The first cast repainted with `renderDashboard()` after each answer. The Agent Alerts strip above the pillars is rebuilt about 50ms after a dashboard render, so for that moment the page was up to 950px shorter and the browser moved the scroll with it. Ushane would have pressed Done and been looking at something else.

**Rule.** An answer repaints `#ushanePillars` alone (`bbPillar` paint seam), and `renderDashboard` keeps the existing `#bbv-agent-alerts-section` node and puts it back, so a timed redraw does not shorten the page either. The control is one shared source, `~/bb-systems/pillar-answer/parts/`, cast by its `install.py`: change it there.

**Lesson.** A control inside a long page repaints itself, not the page. Test a button by measuring where it is before and after the press, with the page scrolled to it: a check that only reads the saved row passes while the screen jumps.

**Proof, seen 16 Dec.** `~/bb-systems/pillar-answer/checks/walk.mjs` with `ONLY=video`, 390 and 1440: "an answer does not move the page" and "a timed redraw does not move the page" both within 2px, 48 of 48.


## L-VID-SAT (16 Dec 2026): Saturday on the Weekly Plan
Six columns, Monday to Saturday; `weekly_plan_cells.day_of_week` 6 is Saturday. The day count lived in a dozen places (two name lists, two loops, three `[1..5]` arrays, the next-day guard, the carry-over landing day, a colspan, two min-widths). The phone alert has its OWN day list inside the database function `bb_notify_on_plan`: a day missing there saves fine and alerts nobody, silently, because the trigger swallows its errors. Any new day is added in both places.
