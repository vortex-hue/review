# Final review (deep redo): clip1 (Swe1A.mp4, 34:00)

_Practice review for learning. Evidence this time: AutoQC (video-only), Metadata.rtf line by line, the full small.en transcript read end to end (143 segments), and full-resolution frames at 0:30, 6:50, 11:00, 20:50, 27:50, 29:50, 32:40 and 33:54 (plus the 6 s edge frames for the first 150 s and last 240 s). No TaskRecorder folder, deliverables.zip or idea text was supplied: those items are **Unverified, not counted against the writer**. The previous version is kept at `review_work/old/review-final_prev.md`._

## Decision: **Send for Edits**. Confidence ≈93%
Two independent fails I am about 90% sure of: **Q4 narration** (more than a dozen minutes of content-free narration over meaningful typing) and **Q13 no epilogue**. Q5 supports them. 1a and 1b are judgment calls and do not carry the decision.

Note on Q13: the file is exactly 34:00.000 long and the narration is cut mid-sentence ("…rice still gets the template"). That looks like a trimmed export. If this is the writer's full submission, Q13 is a Fail; if the full recording continues, Q13 would need the full file.

## AutoQC pre-check (run first)
- Length 34:00 PASS. Silence ≥15 s: none on the audio track (note: AutoQC measures level, not content, so it does not catch the filler narration below).
- Metadata: 6 numbered steps; Topology tags present. NOTE: "firefok" typo in Topology.
- FLAG: TaskRecorder folder and deliverables.zip absent (folder contents, not a writer finding). Typing share, click pause and shortcuts could not be measured. My estimate of typing time: 3 min (`test-set.txt`, 9:09-12:12) + 13 min (`measure.mjs`, 13:03-26:04) ≈ 16 of 34 min ≈ 47%, above the 35% coding limit (AutoQC-only item; confirm with the TaskRecorder log).

## 1. Does Metadata.rtf match the screen recording?
| Metadata claim | On screen | Match |
|---|---|---|
| Domain Software Engineering, Brown Field | Existing Next.js repo `home-cooking` opened with File > Open (1:41-2:04) | Yes |
| Main app: Zed | Zed has the editor and terminal for ≈32 of 34 min; Firefox is secondary | Yes |
| Request text = TaskRecorder Task Description | Frame 0:30: TaskRecorder text is word for word the Goal notes and the Request; no "Goal:" label; Used Apps = zed, firefox | **Yes** |
| Topology: zed (CREATE) → firefox (LOOKUP) → zed (MODIFY) → firefox (LOOKUP) → zed (MODIFY) → firefox (LOOKUP) | Zed 1:30-2:45, Firefox 2:45-4:36, Zed 4:36-34:00 **without going back to Firefox**; Firefox stays side by side but shows the stale pre-fix "Home Hähnchen Plate" in every later frame (11:00, 21:15, 29:50, 32:40, 33:54) | **Partly**: the 2nd and 3rd Firefox lookups never happen; verification is in Zed's terminal (`node scripts/measure.mjs`) |
| "Measure which fallback path serves each request" | `source` telemetry added at lines 267/300/328 (6:19-8:15) and printed per list by `measure.mjs` (frame 27:50: `turkish`, `template`, later `dataset`) | Yes |
| "Build and compare candidate fixes against the same test set" | Fix A (remove the `...additions` merge, ≈29:42-30:17) and Fix B (cut the dataset search block and paste it above the template at 274, 31:26-32:56), both re-measured on the same 10 lists | Yes (2 candidates; the opening said 3) |
| "Ship the one that returns real, varied recipes from the app's own data without paid API calls" | After B: 8 of 10 lists return real recipes (`hähnchen, paprika` → Hähnchen-Gemüse-Pfanne, `avocado, pasta` → Cremige Avocado-Pasta, frame 33:54); `reis, käse` and `apfel, zimt` stay on the template by design. **`chicken, paprika` → Geröstete Blumenkohlsteaks (cauliflower, no chicken)**: the writer notices it (33:38) but does not act on it, and never says "I ship B" | Mostly yes |
| Task step 1 (open project, `npm run dev` in the terminal panel) | 1:41-2:45, "ready on localhost 3000" | Yes |
| Step 2 (three test lists in Firefox; Turkish → Biber Dolması, others → template) | One list in Firefox (hähnchen + paprika, 3:25-4:36). The Turkish finding comes later from the script (27:42) | Partly |
| Step 3 (inspect recommend.js, fallback order) | 4:36-6:19: "Turkish first (line ~215), OpenAI returns nothing without a key (~215), template adds the extras (~288), dataset only if the template fails (~298)" | Yes |
| Step 4 (delete the additions at line 289; test in Firefox) | Deleted at 29:42-30:17; frame 29:50 shows the `...additions` spread at **line 290** (the `buildAdditionalIngredients` call is on 289), so the Metadata's 289 matches the screen within one line. The narration says "319" twice in the transcript: listen at 1x; if the writer really said 319, that is a narration error. Tested in the terminal, not Firefox | Partly |
| Step 5 (cut 299-311, paste above 273) | Cut 300-312, pasted at 274 (frame 32:40 shows the cursor at 274:22 on `let leadIngredient;`) | Yes (±1 line, shifted by the telemetry lines) |
| Step 6 (retest all three sets in Firefox) | Not in Firefox; the 10-list terminal run is a stronger equivalent | Partly |
| Steps in the file vs the recording | **Nothing in the Task Description covers the telemetry, `test-set.txt` and `measure.mjs`**, which are about 20 of the 34 minutes | **No** (Metadata incomplete) |

**Metadata verdict:** Request, TaskRecorder text and apps match the recording; the Task Description and Topology do not describe what was actually done. Per the form this is **Q16: fix the file yourself, never send back, never edit the Request.**

## 2. Narration: what, where, why
Read all 143 segments. Navigation steps give what and where with screen positions ("in the project panel, on the left, I click SRC", "in the menu bar, I click File", "dock on the left, I click Zed"). Why for the key choices is given: the telemetry ("a source field that names the path of every answer", 6:07-6:19), the test-set design ("ten lists, three Turkish, five for the dataset, with the English word chicken and the plural tomato, and two to fit no recipe", 8:15-8:36), Fix A ("the smallest change", 27:51), Fix B ("runs the dataset before the template", 31:05).

The problem is the typing. Narration over 16 minutes of meaningful typing is mostly filler (Narration page: any 15 s stretch of meaningful work you cannot follow eyes-closed is a Fail; so are 2+ major misses):

| Stretch | What the narration says | Length |
|---|---|---|
| 9:36-12:12 (`test-set.txt`) | "line three, I fix typo, and line four… and line five… and line six" | 2:36 (content of the lists not said; declared once at 9:18) |
| 15:17-16:36 (`measure.mjs`) | "okay, and still line four", "I check the spielen", "a moment", "and still line four", "I continue line four" | **79 s** |
| 17:06-18:18 | "I check… I fixed typo… double checking… line four, line six, line seven, a moment" | **72 s** |
| 19:07-20:06 | "I fixed typo… still line five… I check the spielen" | **59 s** |
| 21:07-21:36 and 22:01-23:38 | "still on seven… I fixed typo… still line eight… double checking" | 29 s and **97 s** |
| 24:19-25:53 | "I still line ten… I check spielen… I continue line eleven… it's okay" | **94 s** |

Each of these has a screen showing code being typed (frame 20:50: `measure.mjs` open, lines 1-11 visible) with no what or why spoken. **Count: at least 5 stretches of 60 s or more, far past the 15 s test and the 2-major-miss rule.** Q4 Fail, ≈92%. Note that AutoQC's silence check passes because there is speech, which is why the reviewer has to listen for content.

## 3. 1a Complexity: Expertise (judgment call)
Tests: SWE Complexity Guidelines ("too procedural" if mostly mechanical coding; **a small fix can meet the bar if root cause isolated, options weighed against a measurable constraint and fix verified; backed by a general-purpose harness that reproduces and measures**; writer must say why this small change is right and why larger alternatives were rejected) and the audit lessons (core work on camera; 3+ real judgment calls).
- **Core work on camera:** yes. The hypothesis, telemetry, harness and both fixes are typed or edited live.
- **Judgment calls, counted:** (1) hypothesis "the dataset is never reached because the template step never fails" from reading the code (5:44-6:07); (2) instrument with a `source` field instead of guessing (6:07-8:15); (3) test-set composition that probes Turkish, dataset, English-vs-German and no-recipe lists (8:15-8:36); (4) fix A first (smallest change) then B, chosen by a measured result (30:30-33:28). That is 3+.
- **Weaknesses:** the fix itself is small (remove four hard-coded additions; move one block); the harness is partly tailored (it contains exactly the cases that reveal the answer); "why not the larger alternatives" (for example a match-quality threshold, the weak `chicken` → cauliflower match) is not discussed, and the writer never says which fix ships.
- **Verdict: Pass with growth note, ≈60%.** It meets the "small fix with a measuring harness" shape of the guidance; the shortfall is narrow. I changed my mind from the earlier Fail: root cause isolated by telemetry and an A-vs-B comparison by a measured count are what the guide asks for. 1b: **Pass with growth note, ≈65%** (stages build; input materially changed; output verifiable; two candidates only). Neither is needed for the decision.

## 4. Checklist
| Item | Name | Result | Evidence and rule | Sure? |
|---|---|---|---|---|
| 1a | Complexity: Expertise | Pass with growth note (judgment) | §3 | ≈60% |
| 1b | Complexity: Workflow | Pass with growth note (judgment) | §3 | ≈65% |
| 4 | Narration accuracy | **Fail** | §2 (5+ stretches ≥59 s of filler over meaningful typing; 15 s rule) | ≈92% |
| 5 | Intentionality | **Fail** | About 16 of 34 min typing 10 test lines and 12 script lines, with about 10 "check the spelling" and 11 "fixed typo" loops: simple actions far longer than the work needs across much of the video (Q5: slow narration counts too) | ≈80% |
| 6 | Workflow shown (task + idea) | Pass with growth note | Goal done on camera (root cause, telemetry, same-set comparison of A and B, result read at 33:28-33:59). Steps 2, 4 and 6 say "in Firefox" but the terminal check is equal or stronger; audit lesson: that is a Metadata fix. Idea text and zip unverified | ≈75% |
| 7 | Opening and start | Pass | 0:00-1:05: goal, input (`recommend.js`, Turkish search), plan (show bug, telemetry, 10-list script, candidates, ship best); Goal notes beside TaskRecorder (frame 0:30); TaskRecorder minimized 1:05; project opened by File > Open on empty Zed (1:41-2:04) | ≈90% |
| 8 | Audio clarity | Unverified | Transcript garbles ("receiver", "FreeFox", "spielen"); can't separate accent from ASR. Listen at 1x | n/a |
| 9 | Window visibility | Pass (sampled) | Zed left, Firefox right, no overlap in any frame I viewed | ≈85% |
| 10 | Disallowed AI use | Pass (sampled) | Zed completion/hover only; no AI panel. Confirm Zed edit predictions are off | ≈85% |
| 11 | PII | Pass | German locale; `user@localhost`; desktop folder names; a town name in a Firefox tile: none is a full name, photo or listed identifier | ≈85% |
| 12 | Licensing | Unverified | No zip or Studio card | n/a |
| 13 | Epilogue | **Fail** | Last frame 33:54: Zed + Firefox, TaskRecorder not up; narration ends mid-finding. No reflection (see the 34:00.000 note above) | ≈90% |
| 14 | Main app | Unverified | Zed has most screen time; Zed is capped for ideas approved on/after Dec 5 (Changelog Dec 5); clock reads Thu 10 Dec. Needs the idea's approval date | n/a |
| 15 | Clock with seconds | Pass | 10:53:55 at 0:30 (frame) and 11:27:19 at 33:54 (frame) | ≈95% |
| 16 | Metadata.rtf | Fix the file (never send back) | §1: "firefok"; Topology and Task Description do not describe the telemetry, harness and terminal verification | ≈90% |
| 17 | Decision | **Send for Edits** | Q4, Q13 (+ Q5) | ≈93% |

## 5. Why earlier versions disagreed, and what I settled
| Point | v1 | review.md | rewrite.md | prev final | This final |
|---|---|---|---|---|---|
| 1a / 1b | Fail / Fail | Fail / Fail | Pass-growth / Pass-growth | Pass-growth / Pass-growth | Pass-growth / Pass-growth (≈60%): telemetry + measured A vs B fit the SWE guide's small-fix pattern |
| 4 | Fail | Fail | Fail | Fail | **Fail**, now with six timed stretches |
| 5 | Pass-growth | Fail | Fail | Fail | Fail (≈80%) |
| 6 | Fail | Fail | Pass-growth | Pass-growth | Pass-growth: Goal done; "Firefox" wording is a file fix |
| 13 | Fail | Fail | Fail | Fail | Fail, with the trimmed-export caveat |
| Metadata line numbers | "289 vs 319" mismatch | same | same | same | **Not a mismatch**: the screen shows the spread at line 290 (call at 289); only the narration (per ASR) says 319 — listen |
| Metadata fixes in writer feedback | yes | yes | yes | no | **No**: the reviewer fixes the file |
| Missing zips as a writer fail | yes | yes | yes | yes | **No** |

## 6. Writer-facing feedback
MM/DD @ HH:MM TZ, Review #1, REVIEWER NAME

Hi ___, I've completed my review of task ___. Your opening is clear (goal, input, plan), you open the project on camera, find the cause by reading the fallback chain, add a `source` field so each answer names its path, and compare two fixes on the same 10 lists. But the items below need to be fixed before I can approve it.

Requires a re-record:
- Epilogue: the video ends at 34:00 mid-finding with Zed on screen. Before you bring up TaskRecorder, give up to 4 minutes covering at least two of: how you verified, key decisions and why, challenges, result quality and weaknesses, what you'd do differently, one expert tip.
- Narration while typing: from 13:41 to 26:04 you type `measure.mjs` while saying "still line four", "I fixed typo" and "I check the spelling" (for example 15:17-16:36, 17:06-18:18, 22:01-23:38, 24:19-25:53). Say what each block does and why in one sentence, and where you are. The same applies to `test-set.txt` (9:36-12:12): say what the lists are testing.
- Dragged-out typing: about 16 of the 34 minutes go on `test-set.txt` and `measure.mjs`. Prepare a generic harness that only reproduces and measures (list it as a starting input) and use the recording for the investigation and the fixes. Keep each typing segment to 45 seconds or less.

Growth notes (did not block approval):
1. Say which fix you ship and why B beats A, and why you rejected larger alternatives.
2. You notice at 33:38 that `chicken, paprika` returns cauliflower steaks with no chicken. Turn that into a decision: add a match-quality threshold and measure it on the same list.
3. Pause about a second after each click so the result shows on screen.
4. Check the fix in Firefox on the page as well, as your task steps say, or change the steps.

Please run full AutoQC again after changes before resubmitting. Address every required fix together. Approval depends on the completed review; the next submission is not guaranteed approval.

## 7. Reviewer notes (not for the writer)
- Fix Metadata.rtf yourself: "firefok" → "firefox"; make the Task Description list the telemetry, `test-set.txt` and `measure.mjs` steps and the terminal check, and the Topology match what is on camera. Do not edit the Request (it already matches the TaskRecorder text).
- Internal Note: length 34:00, no flag; recorded Thu 10 Dec.

## 8. Human to-do
- Listen at 1x to 15:17-16:36, 22:01-23:38 and 29:10-29:45 (does the writer say 290 or 319 at the additions line?).
- Check the idea's approval date for Zed (Dec 5 cap) before submitting.
- Confirm there is no longer recording behind this 34:00.000 file.
- Open the TaskRecorder log for the real typing share (my estimate ≈47%).

## 9. What would change this decision
- To **Approve with growth notes**: the full recording has an epilogue (Q13) and a 1x listen shows the typing narration is clear (Q4). Unlikely: the 59-97 s stretches are plain in the transcript.
- To a **firmer Send for Edits**: the TaskRecorder log confirms typing above 35%.
