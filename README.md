# Visuomotor rotation & interlimb transfer: right- vs. left-handers

A browser-based reaching experiment for testing the **Dynamic Dominance Hypothesis** in right- and
left-handers. Participants make point-to-point mouse movements to targets while the cursor is
silently rotated 30°. They adapt with one hand, then switch to the other hand, so you can measure
how much of what was learned transfers, and in which direction.

* Runs entirely in the browser: one `index.html` file with no build step, hosted free on GitHub Pages
* About **2.5–3 minutes** per participant, including consent and questions
* Saves data to an **OSF project** (via DataPipe) and/or lets you **download CSV** files
* Works with Prolific (participant IDs from the link, completion redirect)
* Includes a Python analysis script and a browser "bot" for testing

---

## The session

| # | Screen / block | Hand | Cursor | Reaches |
|---|---|---|---|---|
| 1 | Consent, mouse check, window-size check | | | |
| 2 | Edinburgh Handedness Inventory, short form (4 items) + self-reported dominant hand | | | |
| 3 | `baseline_untrained` | Untrained | Visible, normal | 8 |
| 4 | `baseline_trained` | Trained | Visible, normal | 8 |
| 5 | `adaptation` | Trained | Visible, **rotated 30°** (no warning) | 24 |
| 6 | `transfer` | **Untrained** (switch immediately) | Visible, **rotated 30°** | 8 |
| 7 | `aftereffect` | Trained | **Hidden** | 4 |
| 8 | 3 questions: noticed the rotation? used an aiming strategy? really switched hands? | | | |

There are 52 reaches and 3 hand switches. Each reach takes about 1.8–2.2 s.
Four targets sit on the diagonals (45°, 135°, 225°, 315°). One "cycle" means one reach to each target, in shuffled order.

**Each reach:** the participant holds the cursor in the start circle for 250 ms, then the target appears. They make one quick
movement and **stop on the target**. The movement is considered finished when speed drops below 10% of peak speed for 80 ms. The endpoint stays on screen for 350 ms (the target turns green on a hit). On the way back, the cursor is hidden and a ring shows the distance from the start, so the return trip gives no clue about the rotation.

**Conditions** (between participants): training hand (dominant / non-dominant) × rotation
direction (clockwise / counter-clockwise). Combined with handedness, this gives the 2 × 2 design:
right/left-handers × trained dominant/non-dominant.

### How transfer is measured

The design follows Sainburg & Wang (2002). Each hand's performance **after the other hand trained**
(the first cycles of `transfer`) is compared with the same hand's performance **when naive** (the first cycles of
`adaptation` in participants who trained that hand). No extra control group is needed.

The Dynamic Dominance Hypothesis predicts:
* **Initial direction error** (planning) transfers from **non-dominant → dominant**
* **Final position error** (endpoint control) transfers from **dominant → non-dominant**

The question for handedness is whether left-handers show the same asymmetry, a mirrored one, or a weaker one.

The final hidden-cursor block measures the trained hand's **implicit aftereffect**.

---

## Quick start

1. **Try it locally:** open `index.html` in Chrome, Edge or Firefox. Add `?debug=1` to the end of the
   address for a 20-reach version that skips the questions.
2. **Put it online with GitHub Pages:**
   * Create a new GitHub repository and upload these files.
   * Go to **Settings → Pages → Source: Deploy from a branch → `main` / root**.
   * Your study is now at `https://<username>.github.io/<repo>/`.
3. **Connect OSF** (optional): see below.
4. **Pilot it** on yourself with both hands, then run a few pilot participants.

## Configuration

Everything is in the `CONFIG` block at the top of `index.html`:

| Setting | Default | Meaning |
|---|---|---|
| `datapipeExperimentID` | `''` | DataPipe ID for saving to OSF. Empty = off |
| `useDatapipeConditions` | `false` | Balanced condition assignment from DataPipe (see below) |
| `showCsvDownload` | `true` | Show "Download CSV" buttons at the end |
| `prolificCompletionURL` | `''` | Shows a "Return to Prolific" button |
| `rotationDeg` | `30` | Rotation size |
| `rotationDirection` | `'random'` | `'cw'`, `'ccw'` or `'random'` |
| `trainingHand` | `'random'` | `'dominant'`, `'nondominant'` or `'random'` |
| `targetAnglesDeg` | 4 diagonals | Target directions |
| `blocks` | see table | Order, hand, feedback, rotation and number of cycles for each block |
| `targetDistanceFrac` | `0.30` | Target distance as a fraction of the window's smaller side (clamped to 150–280 px) |
| `holdMs`, `feedbackMs`, `maxRTMs`, `maxMTMs` | 250, 350, 800, 900 | Timing; slow reaches get a "Start sooner" / "Move faster" message |
| `rawMouse` | `false` | See "Mouse notes" |

**URL parameters** override settings for one participant:
`?train=dominant|nondominant`, `?rot=cw|ccw`, `?pid=...`, `?debug=1`.
Prolific's `PROLIFIC_PID`, `STUDY_ID` and `SESSION_ID` are recorded automatically.

**Longer version:** if you can afford 4–5 minutes, increase `adaptation` to 10–12 cycles and use 8
targets. Adaptation will reach a higher level, which makes transfer effects larger and easier to detect.

## Saving data

### OSF via DataPipe (recommended)
1. Create an OSF project (and a component for the data, if you like).
2. Go to <https://pipe.jspsych.org>, sign in, link your OSF account, and create an experiment pointing at that project.
3. Turn on **data collection**. File validation is optional.
4. Copy the experiment ID into `datapipeExperimentID`.

Each participant creates two files in OSF: `<id>_<time>_trials.csv` and `<id>_<time>_samples.csv`.
If saving fails, the participant sees download buttons and is asked to send the files to you.

**Balanced conditions:** in DataPipe, turn on *condition assignment* with **4** conditions and set
`useDatapipeConditions: true`. Conditions are 0 = dominant/cw, 1 = dominant/ccw, 2 = non-dominant/cw, 3 = non-dominant/ccw.
Note that this balances conditions across all participants, not within each handedness group. If you recruit
right- and left-handers as separate Prolific studies, use separate DataPipe experiments, or fix the
conditions with URL parameters (e.g. four study links per handedness group).

### CSV export
With `showCsvDownload: true`, the final screen has buttons to download both files. You can use this on its own (with no OSF),
for in-person piloting, or as a backup. Turn it off if you don't want participants to see the buttons.

### Prolific tips
* Screen on Prolific's handedness filter and run left-handers as a separate study so you get enough of them.
* Require desktop devices, and say in the study description that a **mouse** is needed.
* Study URL: `https://<username>.github.io/<repo>/?PROLIFIC_PID={{%PROLIFIC_PID%}}&STUDY_ID={{%STUDY_ID%}}&SESSION_ID={{%SESSION_ID%}}`

## Fist grip (whole-arm reaching)

With `gripMode: 'fist'` (the default), participants rest a **loose fist on top of the mouse, pinky side down**, as if
holding an upright handle. They move it with the whole arm, from the shoulder and elbow, with the wrist straight. This turns a mouse
task into planar arm reaching, which is closer to the shoulder–elbow coordination the Dynamic Dominance Hypothesis is about.
It also removes differences in how people hold the mouse, which matters because many left-handers use a right-handed mouse.

This mode adds or changes the following:
* **Card calibration (~20 s).** The participant slides the mouse the length of a bank card (8.56 cm) twice. The page
  measures mouse counts per cm and scales the cursor so that **10 cm of hand travel = the on-screen target distance**
  (`targetDistanceCm`). If the two measurements differ by more than 15%, they repeat it (up to 4 times). Stored as
  `counts_per_cm`, `calib_counts`, `calib_consistent`, `mouse_gain`.
* **Raw mouse input** (no OS acceleration) is requested, so the calibration holds at every movement speed. Only
  Chrome and Edge support this, so other browsers are turned away (`requireChromium`). `raw_mouse` records whether it was granted.
* **Spacebar only**: a fist can't click reliably, so everything continues with the spacebar, pressed with the other hand. Mouse clicks are
  ignored during the task.
* **Slower limits**: "Move faster" at 1200 ms and the timeout at 3 s, because arm reaches are slower than wrist reaches.
* A **desk-space requirement** (about 30 × 30 cm on each side of the keyboard) on the welcome screen.
* An extra **post-task question** about whether they kept the fist grip. "No" is excluded by the analysis script.

Use `gripMode: 'normal'` (or `?grip=normal` in the address) for the ordinary mouse version. To convert sample coordinates to
cm in fist mode: `cm = px × target_distance_cm / target_distance_px`.

**Limits:** you can't see whether people keep the grip or keep their wrist straight. The fist also presses down on the mouse,
so friction differs from a lab manipulandum. Treat this as an approximation of planar arm reaching, and check `mt_ms`
(arm reaches should be noticeably slower than wrist flicks) to catch participants who fell back to a normal grip.

## End-of-session results screen

With `showResults: true` (the default), the final screen shows the participant's own data next to expected values:
* **Reach paths**: cursor paths for baseline, first and last rotated cycles, the first cycle after switching hands, and the hidden-cursor block. Dashed lines show the ideal straight paths.
* **Aim error, reach by reach**: baseline-corrected initial direction error for every reach, colored by hand. Reference lines show:
  * 0° (perfect)
  * 30° (no adjustment)
  * a "typical learner" curve
  * the aftereffect you'd expect if all learning were implicit
* **Landing accuracy**: final position error in each phase compared with the participant's own baseline for the same hand.
* **Summary table**: expected vs. observed values, including the percentage of the rotation compensated, carry-over to the other hand, and aftereffect size.

The "typical learner" curve is `asymptote + (rotation − asymptote)·exp(−k/τ)`, with `expectedAdaptTau` and
`expectedAdaptAsymptoteDeg` in `CONFIG`. **The defaults (τ = 6 reaches, asymptote = 5°) are illustrative**. Replace them
with values from your pilot data or the literature. Set `showResults: false` if you don't want participants to see the debrief.

## Data dictionary (`*_trials.csv`, one row per reach)

Participant columns are repeated on every row: `participant_id`, `ehi_*` items, `ehi_lq` (−100…+100),
`handedness_category` (right ≥ 61, left ≤ −61, else mixed), `dominant_hand` (self-report, R/L),
`dominance_mismatch`, `training_hand`, `trained_side`, `rotation_direction`, `rotation_sign`,
`window_w/h`, `target_distance_px`, `pointer_lock`, `post_*` answers, `session_duration_s`.

| Column | Meaning |
|---|---|
| `block`, `cycle_in_block`, `trial_in_block` | Position in the session |
| `hand_role`, `hand_side`, `hand_dominance` | trained/untrained, L/R, dominant/nondominant |
| `feedback`, `rotation_on`, `rotation_applied_deg` | Trial type (+ = counter-clockwise) |
| `target_angle_deg` | Target direction |
| `rt_ms` | Target onset → hand leaves the start (12 px) |
| `mt_ms` | Movement onset → movement end |
| `peak_speed_px_s`, `time_to_peak_ms` | Kinematics |
| `hand_dir_err_peak_deg` | Hand direction at peak speed − target direction (raw, + = CCW) |
| `cursor_dir_err_peak_deg` | Same for the cursor (= hand + rotation) |
| `hand_dir_err_20pct_deg` | Hand direction when 20% of the distance is covered |
| `hand_comp_peak_deg` | **Normalized** compensation: 0 = none, +30 = full (pools CW and CCW) |
| `cursor_err_norm_peak_deg` | **Normalized** cursor error: +30 = naive, 0 = fully adapted |
| `cursor_final_pos_err_px` / `_norm` | Distance from cursor endpoint to target (px / fraction of distance) |
| `cursor_end_angle_err_norm_deg`, `hand_end_angle_comp_deg` | Endpoint angular error (normalized) |
| `extent_ratio`, `path_length_ratio` | Movement extent and path length ÷ target distance |
| `hit`, `timeout` | Endpoint inside the target; movement ran past 2.5 s |

`*_samples.csv` has the raw trajectory of each reach: `trial`, `t_ms` (from target onset), `hand_x/y`,
`cursor_x/y`. The units are CSS pixels, with the start at (0,0) and +y pointing up.

## Analysis

```bash
pip install -r analysis/requirements.txt
python analysis/analyze.py path/to/csv/folder --out results
```

This produces `participant_summary.csv`, `transfer_table.csv` (naive vs. transferred, Welch t, d, % transfer,
for each handedness group × hand × measure), `model_*.txt` (condition × limb × handedness, SEs
clustered by participant), `learning_curves.png` and `transfer.png`. By default it excludes mixed-handers, anyone who said
they did not switch hands, and anyone with more than 25% timed-out reaches. These can be changed with command-line flags.

### Testing without participants
`tools/simulate_participant.py` runs the real page in headless Chrome with a toy "participant", so you can
check the whole pipeline:
```bash
pip install playwright && playwright install chromium
python tools/simulate_participant.py --hand L --train nondominant --rot cw --out data/sim
python analysis/analyze.py data/sim --out results_sim
```
The simulated data are only for testing the code. They say nothing about real behaviour.

## Mouse notes and limitations

* **Pointer lock.** After "Start", the page captures the mouse, so the rotated cursor can't run into
  the screen edges. Esc pauses the task, and the interrupted reach is repeated. If a browser refuses pointer lock, the task
  falls back to normal mouse tracking and records `pointer_lock = 0`.
* **Mouse acceleration.** By default the cursor moves the way the participant is used to, including the operating system's
  acceleration. Acceleration changes movement *extent* but barely changes *direction*, so direction measures are robust.
  `rawMouse: true` turns acceleration off, but then sensitivity depends on each mouse's DPI. Pilot it before using it.
* **Hand switching can't be verified** online. The task asks for it with a picture, waits at least 2 s, and asks afterwards.
  Also check whether non-dominant baseline reaches look slower and more variable than dominant ones.
* **Short adaptation.** In 24 rotated reaches, much of the learning is deliberate re-aiming rather than implicit
  recalibration. The post-task strategy question and the hidden-cursor aftereffect help separate these.
* **Screens differ.** Errors are reported both in pixels and relative to the target distance. Use the relative measures.

## References

* Sainburg, R. L., & Wang, J. (2002). Interlimb transfer of visuomotor rotations: independence of direction and final position information. *Experimental Brain Research*, 145, 437–447.
* Veale, J. F. (2014). Edinburgh Handedness Inventory – Short Form. *Laterality*, 19(2), 164–177.
* Tsay, J. S., et al. (2021). OnPoint: a package for online experiments in motor control and motor learning.
* de Leeuw, J. R. DataPipe: born-open data collection for online experiments. <https://pipe.jspsych.org>

## License

MIT. See `LICENSE`.
