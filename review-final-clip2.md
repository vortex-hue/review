> **Superseded for 1a and Q6 detail by `review-deep.md` (1a is now Fail; decision unchanged).**

# Final review (deep redo): clip2 (Swe2A.mp4, 50:49)

_Practice review for learning. Evidence this time: AutoQC (video-only), Metadata.rtf read line by line, the full small.en transcript read end to end, and full-resolution frames of the code and screens at 24:25, 28:15, 34:00, 39:55, 43:35, 44:15, 44:32, 48:00 and 49:10. No TaskRecorder folder, deliverables.zip or idea text was supplied: those items are **Unverified, not counted against the writer**. The previous version of this file is kept at `review_work/old/review-final_prev.md`._

## Decision: **Send for Edits**. Confidence ≈85%
Below 90%, because 1a is a judgment call. What carries the decision is objective: **the migration writes wrong cents for about 6% of rows, visible on camera at 44:15–44:32, and the check on camera does not notice it** (Q6, Goal "safely migrating the existing records"). 1a (judgment) points the same way. If the approved idea's Expertise/Workflow text is lighter than the recording, 1a would soften, but the data-correctness fail would stay.

## AutoQC pre-check (run first)
- Length 50:49 PASS. Silence ≥15 s none. Metadata: 5 numbered steps, Topology tags present (HeidiSQL, PhpStorm, Firefox).
- FLAG: TaskRecorder folder and deliverables.zip absent (folder contents, not a writer finding). Typing share and click pause not measurable. AutoQC has no complexity check in this mode.

## 1. Does Metadata.rtf match the screen recording?
| Metadata claim | On screen | Match |
|---|---|---|
| Domain: Brownfield; main app PhpStorm | Existing Laravel repo `order-desk`, PhpStorm is open ≈10:18-40:18 (≈30 of 51 min) | Yes |
| Topology: HeidiSQL LOOKUP → PhpStorm CREATE → PhpStorm MODIFY → HeidiSQL LOOKUP → Firefox LOOKUP | HeidiSQL 1:32-9:52 → PhpStorm creates the migration 15:16-30:04 → PhpStorm edits controller/model 30:18-40:18 → HeidiSQL 40:50-44:23 → Firefox 44:45-49:27 | **Yes, exact order** |
| Replace email links with customer IDs | `customer_id` column, FK to `customers.id`, `belongsTo(…, 'customer_id', 'id')` (frames 28:15, 39:55; Foreign keys (1) in HeidiSQL 43:35). But the controller still validates `customer_email` (`exists:customers,email`, frame 34:00) and the `customer_email` column stays (nullable) | Partly (relation yes; email still used by the app) |
| Convert amounts from decimal major units to minor units (cents) | `amount_cents` BIGINT added and backfilled. **Old `amount` DECIMAL(15,2) NOT NULL is kept and still written; the model accessor is named `getOrderAmountAttribute` (applies to an `order_amount` attribute, not `amount`), so the app does not read cents (frame 39:55)** | Partly: column exists, conversion not adopted |
| Safely migrate the existing records | 1,000 rows kept and 1 new row added, but **cents are wrong for rows 19 (34.23 → 3 422) and 23 (38.91 → 3 890), 2 of 31 visible rows** (frames 44:15, 44:32). Cause `(int)($numberOnly * 100)` truncates floats (24:12-24:25; 34.23×100 = 3422.9999999999995). Across 3 400 cent values this hits ≈6%, so about 60 of 1,000 rows | **No** |
| Enforce unique references in controller validation and DB | `unique:orders,order_reference` rule (34:00) plus `$table->unique('order_reference')` (28:15), and the UI rejects a duplicate at 48:57 | Yes, proved on camera |
| Deliver updated app and SQL database with schema and migrated records | App changes shown; DB dump/export not shown; zip not supplied | Unverified |
| Existing interfaces still work | Create-order dialog: string amount rejected (47:31), valid order created (48:01), duplicate rejected (48:57), Total orders 1,000 → 1,001 | Yes |
| Task steps 1-5 | All five on camera (see times above). Step 4 ("confirm … migrated records") only shows columns attached at 44:02-44:23; values are not compared | Done, but not a real check |
| Step 2 says "write migrations" (plural) | One migration | Minor wording; fix the file |

**Metadata verdict:** Request and Topology match the recording's flow; the Request's "safely migrating" and "convert … to cents" are not met in substance. Item 16 itself: Pass with growth note (fix the file yourself; never edit the Request).

## 2. Narration: what, where, why
Read all 197 transcript segments. What and where are given for essentially every major action ("blue Open button at the bottom right", "second icon at the bottom of the right toolbar", "line 106/108/113", "Dock on the right, second icon in the second group").

| Step | What / where | Why | Verdict |
|---|---|---|---|
| Inspect DB 2:26-9:34 | yes | yes ("email is used to relate; amount is a string; reference is not unique", 5:09-6:23) | OK |
| Add `customer_id`/`amount_cents` nullable first (18:11-19:15) | yes | **no** (the safe-migration reason: backfill before NOT NULL is never said) | **Miss 1** |
| Backfill by join on email (19:27-20:09) | yes | implied (email is the only link) | OK |
| `convertAmount` regex strip (23:15-23:55) | yes | yes ("remove white spaces and retrieve only the numbers") | OK |
| `(int)(x * 100)` (24:11-24:25) | yes | cents implied; rounding/truncation not discussed (a correctness bug, not a narration miss) | OK |
| Change to NOT NULL, `->change()` (25:33-26:29) | yes | yes ("tell Laravel I am changing the column") | OK |
| `amount` decimal(15,2) (26:37-26:57) | yes | yes ("accommodate floating point numbers"), but it contradicts the Goal | OK as narration |
| FK, unique, dropIndex (26:57-28:15) | yes | yes ("so it's no longer used as a reference") | OK |
| Controller rules and lookup (33:07-36:42) | yes | yes ("ensure unique", "ensure a number", "fetch customer id") | OK |
| Model fillable, relation, accessor (37:50-40:18) | yes | thin | growth |
| Check at 41:25-44:23 | yes | yes, but the values are not compared | see Q6 |

**Eyes-closed test (15 s):** no stretch lacks content; the garbled passages (13:04-13:35, 22:25-22:41) have words in the transcript. **Count: 1 clear major miss (nullable-first why).** Rule (audit lessons, Narration): 1 miss = growth note, 2+ = Fail. **Q4: Pass with growth note, ≈80%.** The earlier "6 missing whys" count (review.md) was too strict: four of those whys are in the transcript.

## 3. 1a Complexity: Expertise (the main judgment call)
Tests: SWE Complexity Guidelines (Core dev environment and DB tools: "Design, migrate and index relational schemas" is procedural; under 2 YOE = boilerplate/scaffolding/CRUD; 2+ YOE needs added depth, such as a measurable constraint that decides between strategies, or several interacting components) and the audit lessons (core work on camera; 3+ real judgment calls).
- **Core work on camera, hands-on:** yes. The migration, backfill, FK/unique/index changes, controller validation and model changes are typed live (typing share not measurable; roughly 17 of 51 min). Several interacting components (migration, controller, model, DB, UI): yes.
- **Procedural:** moderate. PhpStorm is used as an editor and terminal (no debugger, profiler or SQL console work), HeidiSQL for inspection only. Artisan scaffolding plus a standard migration.
- **Judgment calls, counted:** nullable-first then tighten; backfill by join; integer cents; unique at app and DB level; drop the email index. That is 3+, but each is dictated by the Goal and none is weighed against an alternative or a constraint, so they are "applied patterns" rather than decisions between options.
- **Where it falls short of 2+ YOE:** the Goal's whole point is safe migration, yet no data-safety decisions appear: no pre-check for orphan emails or duplicate references before the unique index (27:39), no dry run or backup, no `down()`/rollback, truncating float conversion, no query comparing `amount` and `amount_cents` after the backfill. An engineer with 2+ years would catch the float issue, and the recording shows no check that would have.
- **Verdict: Fail, ≈65%.** Procedural moderate, theoretical short on data safety. This is the least certain call in the file. It would flip to Pass with growth note if the approved idea promised only a straightforward ID/cents conversion and the reviewer treats the float bug as a Q6 matter only.

## 4. Checklist
| Item | Name | Result | Evidence and rule | Sure? |
|---|---|---|---|---|
| 1a | Complexity: Expertise | **Fail** (judgment) | §3. | ≈65% |
| 1b | Complexity: Workflow | Pass with growth note (judgment) | Stages build (inspect → migrate → controller/model → verify in DB and UI), constraint "no record loss", inputs materially changed, output verifiable. Weakness: no options weighed; verification of the output is not real (Q6). Changed from my earlier Fail. | ≈55% |
| 4 | Narration accuracy | Pass with growth note | §2. | ≈80% |
| 5 | Intentionality | Pass with growth note | Slow narration of trivial navigation (1:23-2:20, 10:03-12:54); refresh that did nothing (41:55-42:24). Not drawn out across most of the video. | ≈80% |
| 6 | Workflow shown (task + idea) | **Fail** | Goal "safely migrating the existing records": the migrated cents are wrong on screen (44:15, 44:32) and step 4's check does not compare values, so the final output is not checked against the Goal's expected result (Pass condition). Plus the unused cents (kept `amount`, misnamed accessor). Idea text and zip unverified. | ≈75% |
| 7 | Opening and start | Pass with growth note | Goal notes open 0:12-1:02; goal, constraint (no record loss) and the 3 changes stated; no named starting input, no phases/decisions. Database and project opened on camera (2:00, 11:15). | ≈85% |
| 8 | Audio clarity | Unverified | Reads clearly in the better transcript; listen at 1x. | n/a |
| 9 | Window visibility | Pass (sampled) | One maximized app at a time in every frame checked. | ≈85% |
| 10 | Disallowed AI use | Pass (sampled) | Only PhpStorm completion; no AI panel. Confirm PhpStorm assistant and full-line completion are off. | ≈85% |
| 11 | PII | Pass | Fake data (`customerNNN@example.test`, "Demo Customer 001"); `tasker` is not a full name; Lagos weather widget is city-level and not a listed PII item. | ≈85% |
| 12 | Licensing | Unverified | No zip or Studio card. | n/a |
| 13 | Epilogue | Pass | 49:27-50:48 (1:21) on the desktop; Firefox minimized; no TaskRecorder in the last frame (50:43). Covers verification, key decisions (precision, uniqueness at both levels), what to do differently. | ≈90% |
| 14 | Main app | Pass | PhpStorm declared, ≈30 of 51 min; recorded Sun 29 Nov, before the Dec 5/7 caps (and PhpStorm is not capped). | ≈90% |
| 15 | Clock with seconds | Pass | 10:00:50 at start; 10:51:29 at the end (frame 50:43). | ≈95% |
| 16 | Metadata.rtf | Pass with growth note | §1. Topology and flow match; "migrations" plural, and the Request's "convert/migrate" claims are not met. Fix small slips yourself. | ≈80% |
| 17 | Decision | **Send for Edits** | Q6 Fail (data), 1a Fail (judgment). | ≈85% |

## 5. Why earlier versions disagreed, and what I settled
| Point | v1 | review.md | rewrite.md | prev final | This final |
|---|---|---|---|---|---|
| 1a | Fail | Fail | lean Fail | Pass/growth | **Fail, ≈65%** (data-safety shortfall) |
| 1b | Fail | Fail | Pass/growth | Pass/growth | **Pass/growth, ≈55%** |
| 4 | Fail | Fail | Pass/growth | Pass/growth | **Pass/growth**: 1 miss (nullable-first why) |
| 6 | Pass/growth | Pass/growth | Pass | **Fail** | **Fail**: wrong cents on screen + unused cents + no real check |
| Decision | Send for Edits | Send for Edits | Send for Edits (zips) | Send for Edits | Send for Edits, ≈85% |

## 6. Writer-facing feedback
MM/DD @ HH:MM TZ, Review #1, REVIEWER NAME

Hi ___, I've completed my review of task ___. You name every control and its screen position, inspect the data before changing it, build the migration, controller and model changes live, test validation and a duplicate reference in the browser, and give a proper epilogue. But the items below need to be fixed before I can approve it.

Requires a re-record:
- Migrated cents are wrong. `(int)($numberOnly * 100)` (24:12-24:25) truncates floats: order 19 shows 34.23 → 3 422 and order 23 shows 38.91 → 3 890 (HeidiSQL 44:15-44:32), and the same happens for about 6% of the rows. Use a conversion that rounds (for example `round($n * 100)`) and, on camera, compare `amount` and `amount_cents` for the whole table (a query such as `amount_cents <> ROUND(amount * 100)` should return 0 rows). This is the "safely migrating existing records" step of your Goal and your step 4.
- Finish the conversion. You keep `amount` DECIMAL NOT NULL and still write it, and the accessor is named `getOrderAmountAttribute`, so the app never reads `amount_cents`. Either make the app read and write cents and explain why `amount` stays, or retire the old column, and show it working in the browser.
- Show the data-safety decisions your Goal promises: check for duplicate references and for orders whose email matches no customer before the unique index and NOT NULL (27:39), say how you would roll back, and weigh at least two approaches (for example join-in-PHP loop vs a single SQL UPDATE) against a stated constraint such as "no record lost, no value changed".
- Say why you add `customer_id` and `amount_cents` as nullable first and tighten after the backfill (18:11-19:15).

Metadata.rtf (update for the new recording): "migrations" (plural) matches one migration or add the second; say that the app still accepts `customer_email` if that stays.

Growth notes:
1. Name the starting input in the opening (the Laravel app and the `order_desk` database with 1,000 orders and 200 customers).
2. Give each location once for routine clicks (1:23-2:20, 10:03-12:54).
3. Pause about a second after each click so the result shows.
4. In the epilogue, name the weaknesses of the result.

Please run full AutoQC again after changes before resubmitting. Address every required fix together. Approval depends on the completed review; the next submission is not guaranteed approval.

## 7. Internal Note
Length 50:49 (no flag). Recorded Sun 29 Nov, so the Dec 5/7 main-app caps do not apply; PhpStorm is not capped anyway.

## 8. Human to-do
- Listen at 1x to 18:11-19:15, 23:15-24:25 and 41:25-44:23 to confirm the narration count (Q4) and that the writer does not mention the wrong values.
- Open the 1,000 rows (or run the compare query) yourself to confirm the wrong cents are not limited to the two frames I read.
- Read the approved idea's Expertise and Workflow answers: if they promise safe-migration checks (pre-checks, rollback, verification), 1a is a clearer Fail; if they promise only a straightforward conversion, 1a softens and the decision rests on Q6.
- Confirm deliverables.zip has the app, the SQL/database output and the inputs used; check TaskRecorder apps against the Topology.

## 9. What would change this decision
- To **Approve with growth notes**: you judge the 1-cent errors immaterial (I would not, given "safely migrating") and also pass 1a.
- To a **firmer Send for Edits**: the idea text emphasises safe migration, or the whole table shows more wrong rows.
