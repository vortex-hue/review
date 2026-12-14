# Final review (deep redo): clip3 (Clip3.mp4, 14:47)

_Practice review for learning. Evidence this time: AutoQC (video-only), Metadata.rtf line by line, the full small.en transcript read end to end (150 segments), and full-resolution frames at 0:00, 7:00 (data after cleanup), 9:20, 10:40, 13:20 and 14:45 plus a crop of the Docs profile corner. No TaskRecorder folder, deliverables.zip or idea text was supplied: **Unverified, not counted against the writer**. The previous version is kept at `review_work/old/review-final_prev.md`._

## Decision: **Send for Edits** (re-record). Confidence ≈97%
Six independent fails I am 90%+ sure of: **length 14:47 (<15:00), Q6 (Goal step 2 never done; chart is a row count), Q7 (no opening, no Goal notes), Q11 (face photo in the Docs profile corner), Q13 (no epilogue), Q15 (clock without seconds).** Any one of them is enough.

## AutoQC pre-check (run first)
- FLAG: Video length 14:47 (writer range 15:00-59:59; the Dec 4 rule: re-record for length alone below 15:00). Silence ≥15 s: none. Metadata: 4 numbered steps; Topology tags present (Sheets, Docs).
- FLAG: TaskRecorder folder and deliverables.zip absent (folder contents, not a writer finding).

## 1. Does Metadata.rtf match the screen recording?
| Metadata claim | On screen | Match |
|---|---|---|
| Domain: Business Operations; main app Google Sheets | Sheets is the main app (≈1:15-13:35); Docs at the end. Domain is outside a Software & AI queue | Yes (note the queue) |
| Topology: Sheets (MODIFY), Docs (MODIFY) | Sheets 0:15-13:35, Docs 14:11-14:47 | Yes |
| Request: remove duplicates, trim whitespace, clean up formatting on several columns | Remove duplicates (1:59-2:20), Trim whitespace (2:54-3:05), Cleanup suggestions for columns B, H, I "accept all" (3:48-5:26), trim all / duplicates (6:21-6:45) | Yes |
| **"Add conditional formatting to highlight North American sales with gross margins over 80%"** | **Never done.** No "conditional", "margin" or "80" anywhere in the 150 transcript segments; no formatting panel or highlighted rows in any frame. The data still has `north america` / `North America` / `NORTH AMERICA` and margins as `72%`, `0.88` and `0.68` (frame 7:00), which is exactly what the step would have had to deal with | **No** |
| Create a chart "showing the product sales by SKU" | Chart created at 9:08-10:42 via Insert > Chart, suggestion "Count of Product_SKU" accepted ("it's giving me the count that was sold, which is good"). It counts rows, not sales, and case variants split the SKUs (frame 14:45: `arm-x900-pro` and `ARM-X900-PRO` are separate bars) | Partly |
| Save it as an Excel format file | File > Download > Microsoft Excel, saved to Downloads (12:00-13:20) | Yes (but **not** in the numbered Task Description) |
| Import the chart into a sales report in Google Docs | Chart copied 11:34-11:52, pasted into the doc "Q3 Sales Report" at 14:24-14:44 | Yes |
| Request = TaskRecorder Task Description | Not checkable: TaskRecorder is never shown, because there is no opening (Q7) | Unverified |

**Metadata verdict:** the Request describes more than the video does (conditional formatting missing) and the numbered Task Description omits the Excel save. Per the form this is **Q16: fix the file yourself, never send back, never edit the Request.** The missing conditional formatting is a Q6 matter, not a file matter.

## 2. Narration: what, where, why
Read all 150 segments. **What and where are excellent**: "bottom left corner of the desktop … second option from the bottom, Google Sheets", "bottom right of that pop-up where it says Remove duplicates in green", "the Insert menu … about halfway down until I see Chart". This meets the Narration page's bar that a where must give a screen position.

| Step | Why given? |
|---|---|
| Remove duplicates (1:28) | Yes: "some duplicates inadvertently got added" |
| Trim whitespace (2:20-2:33) | Yes: "extra white space isn't good for spreadsheets" |
| Cleanup suggestions for B, H, I (3:05-3:25) | Yes: dates and dollar amounts not formatted; previews each field before accepting (4:21-5:12), so "accept all" is not blind |
| "Good enough for now" (7:05) and moving on without checking the remaining inconsistencies | **No**: the stop condition is not explained (mixed case and margin formats remain, frame 7:00) |
| Chart type and metric (9:55-10:42) | Weak: "a product SKU chart, which is nice … the count that was sold, which is good" does not say why a count of rows answers "sales by SKU" |
| Excel save (12:00) | Yes ("save it quickly and download it"), it is in the Request |
| Copy then paste into Docs | Yes |

**Count: 1 clear major miss (chart metric), 1 arguable (the stop at "good enough")**. No 15 s stretch lacks content. Rule: 1 = growth note; 2+ = Fail. I read the second as a growth note: the writer does say the data "is looking better" (8:00) and the decision is a quality call, not a method choice. **Q4: Pass with growth note, ≈75%.** This is the lowest-confidence item in the file but it is not needed for the decision.

## 3. 1a Complexity: Expertise
Tests: Form Q2 and the audit lessons (core work on camera; 3+ real judgment calls; mostly low-action work fails).
- Procedural: every action is a built-in one-click Sheets feature (Data cleanup → Remove duplicates / Trim whitespace / Cleanup suggestions "accept all", Insert > Chart with a suggested type, copy/paste, Download as Excel). No formulas, no conditional-format rule, no pivot/query.
- Theoretical: no decision needing 2+ years of domain experience is made or explained: no choice of duplicate key, no treatment of margin formats (0.88 vs 88%), no region/SKU normalisation, no check of results.
- **Fail, ≈90%.** Judgment calls counted: 0 real ones.

1b: stages are sequential but there are no choices with a constraint, the input is only lightly changed (built-in cleanup), the output is not verified (the chart is a row count), and the promised conditional formatting is absent. **Fail, ≈88%.**

## 4. Checklist
| Item | Name | Result | Evidence and rule | Sure? |
|---|---|---|---|---|
| 1a | Complexity: Expertise | **Fail** | §3 | ≈90% |
| 1b | Complexity: Workflow | **Fail** | §3 | ≈88% |
| 4 | Narration accuracy | Pass with growth note | §2 | ≈75% |
| 5 | Intentionality | Pass with growth note | Verbose cursor narration ("I'm gonna move my cursor down about halfway"); a stall and reload (8:24-8:48, handled openly); chart dragged half off screen and recovered (10:54-11:24); "click on data cleanup just to see if it has anything else" (7:25-7:49) is padding. Not most of the video | ≈75% |
| 6 | Workflow shown (task + idea) | **Fail** | Task step 2 (conditional formatting, North America, margin over 80%) never happens; step 3's chart is a count, not sales by SKU (frame 14:45). Rule: Fail if part of the Goal isn't done on camera | ≈95% |
| 7 | Opening and start | **Fail** | Frame 0:00 is the empty desktop (Chrome menu, "Wed Dec 2 9:17 PM"), no Goal notes, no TaskRecorder; first words "the first thing I want to do in my task is to open up the spreadsheet". No goal, input or plan statement. CSV loaded on camera (0:15-1:14) is fine | ≈95% |
| 8 | Audio clarity | Unverified | Reads clearly; listen at 1x | n/a |
| 9 | Window visibility | Pass (sampled) | One Chrome window; Finder dialogs brief | ≈85% |
| 10 | Disallowed AI use | Pass (sampled) | "Ask Gemini", the Gemini icon and "Summarize this data" chips are visible but never used; "Cleanup suggestions" is a built-in feature the task asks for | ≈80% |
| 11 | PII | **Fail** | Crop of frame 14:45: Google Docs top-right account shows a **photo of a face**. PII page: "App profile corners … the writer's name or photo in the top-right account area of … Google Docs … photo of face even if the icon is small." Visible from the Docs open at 14:11 to the end. The Sheets avatar is the "S" initial (fine) | ≈90% |
| 12 | Licensing | Unverified | Self-made CSV; no zip or Studio card | n/a |
| 13 | Epilogue | **Fail** | Last words "now I've got my chart right in the middle of the window" at ≈14:44 after the paste; no reflection; TaskRecorder never shown | ≈95% |
| 14 | Main app | Pass | Sheets is capped for ideas approved on/after Dec 5 (Changelog) but the recording is dated Wed Dec 2, so the idea predates the cap. The domain is Business Operations (outside a Software & AI queue; note) | ≈85% |
| 15 | Clock with seconds | **Fail** | "Wed Dec 2 9:17 PM" at 0:00 and "9:32 PM" at 14:45: no seconds | ≈95% |
| 16 | Metadata.rtf | Fix the file (never send back) | §1: Task Description omits the Excel save; conditional formatting is claimed but not shown | ≈85% |
| 17 | Decision | **Send for Edits** (re-record) | Six independent fails; length alone requires a re-record | ≈97% |

## 5. Why earlier versions disagreed, and what I settled
| Point | v1 | review.md | rewrite.md | prev final | This final |
|---|---|---|---|---|---|
| 4 | Fail | Fail | Pass-growth | Pass-growth | **Pass-growth**: whys present except the chart metric; no content-free stretch |
| 11 | Fail (likely) | Unverified | Possible Fail | Fail | **Fail**: face photo confirmed in the full-resolution crop |
| 14 | "Dec 10, capped" | Unverified | Not decidable | Pass | **Pass**: recorded Dec 2, before the Dec 5 cap |
| 15 | Fail | Fail | Fail | Fail | Fail (frames show no seconds) |
| Mercor logo in the Sheets profile | noted | noted | not confirmed | not used | not seen in the full-res frames I checked |
| Metadata fixes in writer feedback | yes | yes | yes | yes | **No**: the reviewer fixes the file |
| Missing zips as a writer fail | yes | yes | yes | no | **No** |

## 6. Writer-facing feedback
MM/DD @ HH:MM TZ, Review #1, REVIEWER NAME

Hi ___, I've completed my review of task ___. You name nearly every control and its screen position, you explain why you remove duplicates, trim whitespace and fix the formats, and you recover calmly when the Insert menu stalls. But the items below need to be fixed before I can approve it.

Requires a re-record:
- Length: 14:47 is under the 15:00 minimum; the missing work below will add to it.
- Opening: start with your Goal notes on screen and state the goal, the starting input (the November sales CSV) and your plan, with TaskRecorder minimized. The video starts on the desktop (0:00) and goes straight to opening the spreadsheet.
- Missing step: conditional formatting for North American sales with gross margin over 80% (task step 2) never appears. Show it and explain the rule, including how you handle `North America` vs `north america` and `0.88` vs `88%`.
- Chart: it shows "Count of Product_SKU", not sales by SKU, and case variants split into separate bars (14:45). Standardise the SKUs first, chart the sales total, and say why that metric answers "sales by SKU".
- Complexity: the work is built-in menu items and "accept all suggestions". Add real decisions (how you standardise Region, Deal_Stage and SKU, margin formats), explain each, and check the result on camera.
- Epilogue: before you bring up TaskRecorder, give up to 4 minutes covering at least two of: how you verified, key decisions and why, challenges, quality and weaknesses, what you'd do differently, one expert tip.
- Clock: the menu bar must show seconds at the start and end ("9:17 PM" and "9:32 PM" now).
- Profile photo: your Docs account photo is visible (14:11-14:47). Use an account without a personal photo, or an initial, before recording.

Growth notes (did not block approval):
1. Say why you stop at "good enough for now" (7:05) when mixed casing and margin formats remain.
2. Skip "just to see if it has anything else" (7:25-7:49) and avoid dragging the chart half off screen (10:54-11:24); each step should move the work forward.
3. Keep your good habit of giving each location once and then naming the action.

Please run full AutoQC again after changes before resubmitting. Address every required fix together. Approval depends on the completed review; the next submission is not guaranteed approval.

## 7. Reviewer notes (not for the writer)
- Fix Metadata.rtf yourself: add the Excel save to the Task Description. Do not edit the Request. Compare the Request with the TaskRecorder text once the writer re-records with TaskRecorder visible.
- Internal Note: 14:47 is below the minimum: a re-record for length alone (Dec 4 rule). Domain is Business Operations (Sheets/Docs), outside a Software & AI queue; check the claim.

## 8. Human to-do
- Look at the Docs profile photo yourself at full size (14:11-14:47).
- Check the idea's approval date for the Sheets cap (the recording date suggests it is grandfathered).
- Listen at 1x to 9:55-10:42 and 7:00-7:12 to confirm the Q4 count.

## 9. What would change this decision
Nothing realistic. Any one of Q6, Q7, Q11, Q13, Q15 or the length rule alone sends it back. Only the Q4 and Q14 calls could move, and neither affects the decision.
