# Final self-audit (before the Dec 1/3 presentations)

**Team Pandas:** Andrew Temo, Mason Friedman, Morgan Waddell, Ryan Carr
**Reviewed:** `main` at `59f0a52` on Nov 29, 2026. This covers everything since the Checkpoint 3 audit:
- the answer to the instructor's audit (step 9, today's screen; PR #23);
- the placebo windows (step 10; PR #25);
- the input hashes and per-spec SDs (PR #26);
- the dashboard's placebo note (PR #27);
- the slides and the README's "What we find" (PR #28).

**Method.** We used the same *Skeptical review* prompt as at Checkpoint 3 (Quick Reference, Starter prompts for coding agents, #5):

> "Review this repo like a skeptical finance professor. Look for look-ahead bias and leakage, merges without validate, unit and frequency mismatches, hard-coded paths or keys, and steps that don't reproduce from run_all.py. List issues ranked by severity; don't fix anything yet."

The reviewer:
- read every file changed since Checkpoint 3 in `code/`, `app/` and `slides/`, plus `run_all.py`, the README and `specs_tried.md`;
- checked every claim in the README, slides and dashboard against `outputs/`;
- rebuilt the project from a fresh clone of `main`, in a new Python 3.12 environment created only from `requirements.txt`, with `python run_all.py` and no other flags.

## 1. What it flagged

Ranked by severity. No finding changes an estimate. One stopped the pipeline on Windows, and two were wording that went further than our outputs.

| ID | Finding | Severity | Real? | Status |
|---|---|---|---|---|
| A | **`run_all.py` stopped at step 10 on Windows.** Step 10 printed its report, which contains "≥". A Windows console uses the cp1252 encoding, which has no "≥", so Python raised `UnicodeEncodeError`. The run stopped before the hand checks. We had only run step 10 with UTF-8 forced (`python -X utf8`), so we missed it. | High | **Yes.** It broke "reproduces from `run_all.py`" for anyone on Windows. | **Fixed:** `run_all.py` runs every step in UTF-8 mode (`PYTHONUTF8=1`), and step 10 prints a plain-ASCII summary. A second fresh rebuild ran end to end (section 3). |
| B | **"Bond losses roughly halved"** (README, slides) overstates the change. The median securities loss / equity fell from 0.21 to 0.13 (−39%) and the 90th percentile from 0.54 to 0.31 (−41%). | Low | **Yes**, for "every number traces to `outputs/`". | **Fixed:** "fell by about 40%" in the README (including one phrase in the team's "What we find" paragraph). The slides now compute the percentage from `fragility_screen_today_summary.csv`. The dated documents (`audits/06_audit_response.md`, the #26–#27 results in `specs_tried.md`) stay as written. |
| C | **"About 10× better than random"** (slide 7) is true for failures (2.9% vs. 0.3%), but for 50% stock falls it's about 5× (6.3% vs. 1.2%). | Low | **Yes.** | **Fixed:** slide 7 computes both multiples from `fragility_screen_scorecard.csv` ("10× … (5× for a 50% fall)"). |
| D | **The last digit of three columns differs across environments.** In the fresh rebuild, `beta`, `kre_beta` and `car_0_2` in `final_dataset.csv` differ from the committed file by at most 9 × 10⁻¹⁶ (`np.polyfit` on a different numpy build). Every other column is identical. | Low | Real, but no reported number moves: every table rounds to 3–4 decimals. | Accept. The committed outputs were built in our working environment. A rebuild in the pinned environment matches them to 15 significant digits. |
| E | **Unpinned inputs changed since Nov 24.** The FDIC institutions file (a weekly refresh) and the yfinance cross-check prices have new hashes in `outputs/input_hashes.csv`. | Low | Real, and expected. | No output changed. This is what the manifest is for: `git diff outputs/input_hashes.csv` shows which input moved. The pinned inputs (CRSP, NIC, NY Fed link, KRE) all matched. |
| F | **The hash check runs after the downloads.** Step 0 reads the NY Fed link before `check_inputs.py` compares its hash. | Low | Real. | Accept. The check still stops the run before any result is computed. The link is a fixed file at a fixed URL, and step 0 saves its raw bytes. |
| G | **The manifest lists whatever is in `data/raw/`.** For example, it includes the `README.md` and `.do` file that came with the CRSP pull, so the list depends on what a teammate keeps in that folder. | Low | Cosmetic. | Accept. Every input the code reads is listed, and the pinned ones are checked by name. |
| H | **"Did not add anything to the model"** (README, "What we find") is strong wording for an insignificant coefficient. | — | Not an error. No specification finds a significant bond-loss effect (0 of 10), and README threat 3 and the slides say "no separate effect we could detect". | No action. The paragraph is in the team's words. |

**What held up:**
- **No look-ahead.** Today's screen (step 9) has no outcomes. It is a current list, and its rules (#26–#27) were committed before any 2026 data was downloaded.
- **The placebo windows (#28) were committed before any code ran.** Commit `9d14df1` comes before `0e744e9`. They use the Dec 2022 predictors on 2022 returns, which `specs_tried.md` discloses; that is fine for a null distribution because nothing is being predicted.
- **Merges are validated.** Every new merge uses `validate=` (step 9: `1:1`). Step 9 asserts its universe is unique on `rssd_id` and on `permco`.
- **Licensing holds.** `outputs/placebo_windows.csv` holds only regression results (coefficient, SE, t, p, mean BHAR per window), never CRSP rows. The dashboard and slides read only `outputs/`.
- **Every number on the slides and the dashboard is read from `outputs/`** at load time. That includes the placebo note (PR #27) and, after findings B and C, the two percentages that had been typed in by hand.
- **The hand checks cover the new steps.** Two new checks (the placebo window count, and one window's coefficient rebuilt from raw CRSP rows) bring the total to 21, plus 1 skipped (the optional FFIEC file).
- **No API keys, passwords or absolute paths in the code.**

## 2. Items left open at Checkpoint 3, now closed

| Item (audits/04) | Closed by |
|---|---|
| A. Inference with one event: placebo windows | PR #25, step 10, `specs_tried.md` #28. Placebo p = 0.084, so the main result is large but only borderline significant. README threat 10, the slides and the dashboard say so. |
| C. Full hashes for the manual inputs | PR #26, `code/check_inputs.py` and `outputs/input_hashes.csv` |
| E. Dated numbers in `PROPOSAL.md` | PR #24, a dated note at the top |
| G. Dashboard labels | Mason's dashboard PRs. The badge and footer no longer say Checkpoint 2; the placebo note was added in PR #27. |
| I. Magnitude SDs | PR #26. Each spec's own SD is used; only R10 moved (−2.1% → −2.0%). |
| Walkthrough (checklist item 10) | Done Nov 24 (PR #24) |
| Instructor audit B1, B2 | PR #23, `audits/06_audit_response.md` |

## 3. Reproduction

| | First fresh rebuild | Second fresh rebuild (with the fix for A) |
|---|---|---|
| Environment | New Python 3.12 venv, `pip install -r requirements.txt` only | Same |
| Manual inputs | CRSP (4 files) and NIC (3 ZIPs) copied in by hand, as in "How to run" | Same |
| Command | `python run_all.py` | `python run_all.py` |
| Result | Stopped at step 10 (finding A). Steps 0–9 ran; all 8 pinned inputs matched. | **Ran end to end:** 21 hand checks PASS, 0 FAIL, 1 SKIPPED (the optional FFIEC file). `regressions.csv`, `placebo_windows.csv`, all screen files and every `.md` report are identical to the committed ones. `final_dataset.csv` differs only in finding D's last digit; `input_hashes.csv` only in finding E. |

## 4. The 10-point checklist (`00_PROJECT_SEEDS`)

| # | Standard | Status | Note |
|---|---|---|---|
| 1 | It reproduces | **OK (minor problem)** | After the fix for A, a fresh clone in a new environment runs `run_all.py` end to end (section 3). Results match the committed outputs. The remaining differences are 10⁻¹⁶ noise in three columns (D) and the unpinned downloads (E), which change no reported number. |
| 2 | Every input has a provenance | **OK** | Every input is in the README table and `data/provenance_log.csv`. Every raw input's full sha256 is in `outputs/input_hashes.csv`; CRSP, NIC, the NY Fed link and KRE are pinned. |
| 3 | Unit of observation is right | **OK** | One row per listed entity (`rssd_id`, also unique on `permco`). One row per placebo window. One row per entity in today's screen, with entities controlled by another listed entity folded into it. |
| 4 | No look-ahead | **OK (minor problem)** | Predictors are from before Mar 9, 2023; screen outcomes start after Mar 13; today's screen has no outcomes. The FDIC data and the NIC industry codes are current vintages (README threat 2; `specs_tried.md` #20). |
| 5 | No LLM leakage | **OK** | No LLM builds any variable, prediction or screen rule. |
| 6 | No p-hacking | **OK (minor problem)** | 28 entries in `specs_tried.md`, each committed before it ran. The main-sample and bank-centric choices came after seeing data, and the alternatives are reported next to them (Checkpoint 3, finding B). The placebo result went against us and is reported as it came out. |
| 7 | Magnitudes, not just stars | **OK** | 1 SD (16 pp) more uninsured deposits goes with a 1.8 pp lower three-day BHAR, against an average of −10.0%. The screen reports precision against base rates. |
| 8 | Checks by hand | **OK** | 21 independent recomputations, at least one per step, all passing; 1 skipped (optional FFIEC file). |
| 9 | Honest limits | **OK** | 11 threats in the README; threat 10 now has the placebo result. The README, slides and dashboard all say "borderline". |
| 10 | We understand it | **OK** | The team walkthrough (Nov 24), plus speaker notes with likely questions and answers for every slide. |
