# Deep review: clip2 (Swe2A.mp4, 50:49): Metadata match, narration, 1a

**Practice only. Never use on a real task.**
What I did this time:
- Read the whole spoken transcript line by line (your `review_work/transcript.txt`, checked against my two passes).
- Looked at the key screens at full resolution: the migration at 28:55, the controller at 36:45, the model at 39:55, HeidiSQL's migrated data at 44:20, the Firefox result at 48:15.
- Re-read the SWE Complexity Guidelines, Changelog (Dec 11/12 narration rules) and the review form.
Not available: `deliverables.zip`, the TaskRecorder folder and the approved idea's Expertise/Workflow answers. Checks that need them are marked and not counted.

## Decision: **Send for Edits**. Confidence ~93%
Two items fail independently: **Q6** (migrated values wrong on screen, ~88%) and **1a** (theory is boilerplate and the money conversion is the classic beginner error, ~85%). The chance that at least one holds is above 90%. Narration (Q4) is borderline and not needed.

## 1. Metadata.rtf against the recording
| Metadata part | On camera | Match? |
|---|---|---|
| Main app: PhpStorm | PhpStorm 10:18–40:18, about 30 of 51 min | Yes |
| Topology: HeidiSQL (LOOKUP) → PhpStorm (CREATE) → PhpStorm (MODIFY) → HeidiSQL (LOOKUP) → Firefox (LOOKUP) | Visits: HeidiSQL 1:47–10:04, PhpStorm 10:18–40:18 (one continuous visit: creates the migration, then edits controller and model), HeidiSQL 40:50–44:33, Firefox 45:08–49:27 | Order matches. PhpStorm is listed twice for one visit: a small file fix, only if you approve. |
| Request: ID-based relationship instead of email | `customer_id` added, backfilled by joining on email (19:27–22:18), FK to `customers.id` (27:18). The `customer_email` column is kept and the controller still takes the email from the form to look up the ID (35:02–36:16). | Yes |
| Request: amounts into minor units (cents) | `amount_cents` added and backfilled by `convertAmount` (22:33–24:49). **Result wrong on some rows (see below).** | Partly: done, but not correct |
| Request: unique order references in controller validation and the database | `unique:orders,order_reference` rule (33:28–34:00) and `->unique('order_reference')` (27:39–27:48) | Yes |
| Request: safely migrating, no records lost | 1 000 orders and 200 customers still there (45:37); the migration ran (30:04). | Records kept; values not all correct |
| Request: "existing interfaces working with the new structure" | Created an order (48:01–48:18, Amount 50.25 shown), rejected a string amount (47:19–47:31) and a duplicate reference (48:57–49:09) | Yes |
| Task step 1: review existing records | 2:26–9:34 | Yes |
| Step 2: migrations (email → ID, cents, unique) | 17:33–28:15, run at 30:04 | Yes |
| Step 3: models and controllers | Controller 33:07–37:11, model 37:50–40:00 | Yes |
| Step 4: confirm schema and migrated records in the database tool | Schema 43:04–43:41, data 44:02–44:23 | **On camera, but the migrated values are wrong and the writer does not notice (below)** |
| Step 5: verify the frontend in the browser | 45:37–49:27 | Yes |

**Migrated values.** At 44:20 the data tab shows `amount` beside `amount_cents`. Zoomed at full resolution, row 19 (ORD-000019) has amount 34.23 and cents **3 422** (should be 3 423), and row 23 has 38.91 and **3 890** (should be 3 891). Rows 17, 18, 20–22, 24–27 are right. The cause is `(int) ($numberOnly * 100)` in `convertAmount` (frame at 28:55; narrated at 24:11–24:25 as "return an integer… multiplied by 100"): 34.23 × 100 is 3422.9999… and the cast truncates (Python: `int(34.23*100)` = 3422). The writer narrates the check ("the customer ID attached and the amount cents columns attached", 44:02–44:23) and never compares a value, then states in the epilogue that the result was verified (50:05–50:14). So the Goal ("safely migrating the existing records") is not met, and the output was not checked against it.

Minor: the new order's cents use `$validated['amount'] * 100` (frame 36:45, narrated 36:42). Stored into an integer column it rounds, so it is fine, but it is the same pattern.

## 2. Narration audit (what, where, why)
Rules used: Changelog Dec 12 (location in order screen > window > control; a miss on a minor action is a growth note); form Q4 (2+ major misses fails; "if you can't tell why a choice was made, it's a miss"); SWE guideline (database queries, business logic, error handling always need a why; routine actions need only the location).

| Time | Major action | What | Where | Why | Verdict |
|---|---|---|---|---|---|
| 1:15–1:47 | Minimise notes, open HeidiSQL | Yes | Yes ("fourth app in the second section of the dock") | Yes | OK |
| 1:54–3:03 | Connect and open the database | Yes | Yes (blue Open button, bottom right; sidebar) | Yes | OK |
| 3:35–9:34 | Inspect orders and customers | Yes | Yes (tabs, panels) | Yes: names each problem (email key, string amount, non-unique reference) | OK |
| 10:04–11:58 | Open PhpStorm and the project | Yes | Yes (dock, open dialog, folders in order) | Yes | OK |
| 12:15–13:32 | Terminal, start server | Partly: garbled ("enter a command PHP at the center") | Yes (right-hand toolbar, second icon at the bottom) | Not stated; the frame at 13:55 shows `php artisan serve` | Minor: listen at 1x |
| 14:19–14:45 | New terminal tab | Says it will type `php artisan serve` | Yes | n/a | **Narration contradicts the action**: the next command (14:51) is `make:migration`. Minor |
| 14:51–15:25 | `make:migration normalize_orders_table` | Yes | Terminal tab 2 | Yes (the purpose) | OK |
| 17:33–19:15 | Add `customer_id` and `amount_cents` | Yes | Yes (line 14, `up` method) | **"Make that nullable… from now it will be nullable": no reason** (existing rows would violate NOT NULL until backfilled; 18:40, 18:55) | **Major miss 1 (clear)** |
| 19:15–22:18 | Backfill: join on email, select, loop, update | Yes, in detail | Lines given | Purpose given ("fill in the customer ID… for existing records"). **No reason for a row-by-row PHP loop of 1 000 updates instead of one `UPDATE … JOIN`, no transaction, no check for emails with no customer** | Arguable major miss 2 |
| 22:33–24:49 | `convertAmount` | Yes (strip spaces, regex, ×100) | Line 33 | Partly: what the regex keeps, not why `(int)` or what happens with floats | Arguable (same area) |
| 25:00–27:18 | Make columns NOT NULL, order_reference string, amount decimal(15,2), FK | Yes | Yes | "to accommodate floating point numbers" (26:38); the others implied | OK, but see 1a: why keep a decimal `amount` next to `amount_cents`? |
| 27:39–28:15 | Unique index, drop email index | Yes | Yes | Yes ("so it's no longer used as a reference") | OK |
| 28:28–29:08 | Scroll to review before running | Yes | n/a | Yes ("to make sure everything is in order") | OK (minor) |
| 29:25–30:04 | Run `php artisan migrate` | Yes | Yes (terminal input, bottom panel) | Yes | OK |
| 30:18–36:42 | Controller: find store/validate, add unique, numeric, customer lookup, cents | Yes | Line numbers in the open file, after naming the file and folder tree | Yes ("to ensure the amount is always a number", "to fetch the customer ID") | OK |
| 37:11–40:00 | Model: fillable, belongsTo key, amount accessor | Yes | Yes | Yes (retrieve by ID, divide by 100) | OK |
| 40:32–44:33 | Check in HeidiSQL (refresh stumble 41:46–42:19) | Yes | Yes (seventh icon from the left) | Yes | OK |
| 44:45–49:09 | Test in Firefox | Yes | Yes (Create order button top right, fields in order) | Yes | OK |
| 49:27–50:48 | Epilogue | Verification, decisions, what to do differently | n/a | n/a | OK |

- **15 s test:** the longest gap between words is about 18 s (20:57), but the other transcripts have speech there ("update the customer ID field to be the order customer ID"). No 15 s stretch is content-free. Typing is narrated at the intent level throughout (the earlier "single words" claim was an artefact).
- **Count:** one clear major miss (nullable-first), two arguable (backfill approach, `convertAmount`), one narration/action contradiction (14:19). The form fails at 2 or more, so **Q4 is borderline (about 60% Pass with growth note)**. I do not use it in the decision. Your review.md counts 4+ misses and fails it; I think its extra misses are mostly routine actions (growth notes under Dec 12).
- **Where, line numbers:** edits inside an already-open file are located by line number ("line 14, the `up` method"). I treat that as a location after the file and panel were named, a growth note at most.
- Not verified by ear: clarity (Q8), accent, the garbled 13:04–13:32.

## 3. Complexity 1a (Expertise), again from the SWE guideline
**Revised result: Fail (theoretical; procedural is thin), ~85%.** In my earlier versions I called it "Pass with growth note" because I counted the explained design choices. I had not applied the SWE guideline text properly. The guideline's own line: "Under 2 YOE (Fail): basic language syntax, standard library usage, **boilerplate scaffolding**, single-file bug fixes, **CRUD operations**…; 2+ YOE (Meets bar): architecture patterns, concurrency, runtime trade-offs. **The task needs added depth, such as a measurable constraint that decides between strategies, several interacting components.**"

| Test (form Q2 / audit lessons) | Clip2 |
|---|---|
| Procedural: advanced or niche use of the tool | PhpStorm is a text editor plus an integrated terminal. No debugger, profiler, static analysis or database tool inside the IDE. `artisan make:migration` and `migrate` are the standard commands. HeidiSQL is used to look at tables and refresh, not to query. Procedural is basic navigation and typing. |
| Theoretical: decisions needing 2+ YOE, explained | The migration is the standard Laravel pattern: add nullable columns, backfill, tighten to NOT NULL, add FK and unique index. The Goal already dictates each change (email → ID, cents, unique). No options are weighed and no measurable constraint decides anything. |
| Count 3+ real judgment calls | Counting decisions that were made, not dictated, and explained: (1) nullable first then NOT NULL (made, **not explained**); (2) amount stored as cents plus a decimal copy (made, 26:38 gives a weak reason, and contradicts having `amount_cents`); (3) unique at both layers (the Goal asks for it); (4) drop the email index (made, explained). That is at most two explained ones and none is weighed against an alternative. Fails the "3+" count. |
| Core work on camera | Yes, typed live (17:33–28:15, 33:07–40:00). Not a reason to pass: this is a straight line from the task text. |
| Would a less experienced developer get it wrong? (golden-example test) | **They did.** `(int) ($x * 100)` truncating floats is the standard money-handling mistake; an experienced engineer rounds, or avoids floats, or checks migrated values against the originals. The writer's own check shows two wrong rows. |
| Risk points an expert would probe on a live migration | Not probed on camera: duplicate order references before adding the unique index, orders whose email matches no customer before NOT NULL, the 1 000-row loop with no transaction or chunking, a `down()` and rollback, comparing migrated values. |
| "Small change must be backed by a harness; explain why the larger alternatives were rejected" | No investigation or harness (no queries run in HeidiSQL, no count or sum compared) and no alternatives named. |

What would move it to Pass: check the data first (duplicates, orphans, fractional amounts), compare at least two strategies for the conversion or backfill with a stated constraint (for example row-by-row vs one SQL update on 1 000+ rows, decimal vs integer cents), and verify the migrated values against the originals. If the approved idea's Expertise answer promised those, this is also a Q6 fail ("skipping what the idea promised"): I could not read it.

**1b (Workflow): Pass with growth note, ~65%, not used.** Stages build (inspect, migrate, controller, model, schema check, UI check), the input is materially changed, the output is verifiable. The weakness is that the result check does not catch the wrong values. Your review.md says Fail.

## 4. Other items (short)
| Q | Result | Note |
|---|---|---|
| 5 Intentional | Pass with growth note (~85%) | Slow narration of trivial navigation (1:23–2:20, 10:03–12:54, reading the table editor 4:07–5:09); the refresh that did nothing (41:46–42:19). |
| 7 Opening | Pass with growth note (~85%) | Goal notes on screen, 0:00–1:02: goal, what changes, the end condition. Plan is a list of outcomes, not steps; name the starting input (the Laravel project and the Order Desk database). Input loaded on camera (HeidiSQL Open, PhpStorm Open). |
| 13 Epilogue | Pass (~90%) | 49:27–50:48 (about 1:21) before TaskRecorder: verification, decisions, what to do differently. Note the verification claim is wrong (the values were not checked). |
| 14 Main app | Pass (~90%) | PhpStorm declared and on the list. |
| 15 Clock | Pass (>90%) | 10:00:50 at the start; 10:51:26 at the end. |
| 9, 10, 11 | Pass on frames (~85%) | One maximised app at a time; completion lists only, no AI panel seen; fake data. Confirm PhpStorm's AI assistant and full-line completion. |
| 12 Licensing, files, zips | Cannot verify | Not supplied. |
| 16 Metadata | Pass with a small file fix | PhpStorm listed twice for one visit. Never a send-back reason. |

## 5. How this differs from my earlier clip2 reviews and from your review.md
- **1a: Fail now** (v1 lean Fail, v2 Pass with growth note, review-final Pass with growth note). Reason: the SWE guideline's boilerplate/CRUD line, the missing "3+ explained judgment calls", and the money-conversion error.
- **Q6: Fail** (review-final; earlier versions Pass). New evidence: the wrong cents on rows 19 and 23.
- **Q4:** growth note, borderline (v1 Fail; review.md Fail). Details above.
- **1b:** Pass with growth note (your review.md: Fail).
- Same final decision as review.md, with stronger evidence on two items and weaker on Q4 and 1b.

## 6. Feedback to the writer
12/14 @ __:__ WAT, Review #1, REVIEWER NAME

Hi ___, I've completed my review of task ___. You name every control and where it is, inspect the data first, run the migration, and test validation and duplicate references in the browser, and your epilogue is clear. But the items below need to be fixed before I can approve it.

Requires a re-record:
- **Migrated values are wrong.** At 44:20, order 19 (34.23) became 3422 cents and order 23 (38.91) became 3890. `(int) ($numberOnly * 100)` (24:11) truncates floats. Convert without float errors (for example round, or work on the decimal string), and when you confirm the migrated records (step 4), compare several amounts with the originals on camera, including ones like 34.23.
- **Complexity.** The migration follows the standard pattern the task already describes, with no decision weighed against another. Make the live decisions visible: check the data first (duplicate references, orders whose email matches no customer, fractional amounts), compare at least two approaches (for example one SQL update versus a row-by-row loop, or integer cents versus decimal) against a stated constraint, and verify the result against the originals.
- **Reasons.** Say why you add `customer_id` and `amount_cents` as nullable first and tighten later (18:40), and why you backfill row by row (19:27–22:18).

File fixes (I handle Metadata.rtf): list PhpStorm once for its single visit.

Growth notes (did not block approval):
- Say what the first terminal command does (13:04–13:32) and keep the narration in step with the action (14:19 says `php artisan serve`, then you create a migration).
- Name the starting input in the opening; give each location once for routine clicks.

Please run full AutoQC again after changes before resubmitting. Address every required fix together. Approval depends on the completed review; the next submission is not guaranteed approval.
