# AI usage log

Raw material for the report's required AI usage statement (Guidelines §6).
Both teammates: add an entry whenever you use an AI tool. Keep it short.
Format: date · who · tool · what we asked · what we did with the output · how we verified it.

---

## 2026-12-09 · Phil · Claude (Claude Code)
- **Asked:** Read our approved proposal and the course guidelines, and propose a scoped-down workflow and a task split for a two-person team during finals.
- **Used:** We adopted the plan, cut the Lindbladian-gap stretch goal and restricted N to powers of 2.
- **AI flagged, we checked:** on an even cycle the walk only occupies one parity class of sites at each step, so TVD to the full uniform distribution never goes below ~0.5. We checked this by hand on N = 4 and in the data, and adopted the parity-corrected target.

## 2026-12-13 · Phil · Claude (Claude Code)
- **Asked (paraphrased):** "Turn my existing coined-walk notebook into a module that runs on an N-cycle with tunable coin dephasing, using Aer's density-matrix simulator so we get exact probabilities, plus a classical reference."
- **Used:** Claude wrote a prototype of `qwalk.py` that reuses my INC/DEC gates. A first version failed because the Aer noise instruction can't be transpiled; we fixed it by transpiling only the shift and adding the noise afterwards.
- **Verification:**
  1. Aer results vs an independent numpy density-matrix implementation: max difference ~1e-13 for N = 4, 8, 16, 32.
  2. p = 1 reproduces the exact classical random walk (difference ~1e-14), as theory predicts (a fully dephased coin is a classical coin).
  3. N = 4, p = 0, steps 0–4 checked by hand (spread to ±1, then to 0 and 2, revival at x = 2 at t = 4).
- **Asked:** "Write a sweep script and a rough analysis script: TVD vs t, mixing time vs p, and scaling with N."
- **Used:** `sweep.py`, `analysis.py`. TODO (us): check the mixing-time definition against Kendon & Tregenna and the lecture before using the numbers in the report.

- **AI flagged, we checked:** at eps = 0.1 the best dephased walk beat the classical walk (N = 32: 58 vs 96 steps), but the p = 0.1 TVD curve decayed *slower* than the classical one at late times. We re-ran the mixing times at eps = 0.05 and 0.01: the advantage shrinks, then disappears (N = 32, eps = 0.01: best is p = 1, the classical walk). This changed our conclusion from "dephasing speeds up mixing" to "dephasing speeds up *rough* mixing only".
- **Asked:** "Add a figure of the best speedup vs threshold eps, and fit the late-time decay rate of the TVD for each p."
- **Used:** `figures/speedup_vs_eps.png`, `figures/tail_rate_vs_p.png` (added to `analysis.py`).
- **Verification:** the first decay-rate fit gave a negative rate at p = 1, a bug: the fit included Aer round-off (~1e-13). We raised the cutoff to 1e-9, and then the fitted p = 1 rate matched the exact classical value -ln cos(2*pi/N) to 3 significant figures for N = 8, 16, 32.
- **TODO (us):** compare the small-p behaviour (rate roughly proportional to p) with the lecture's weak-dephasing result for the two-site model (gap = kappa/2 for kappa <= 4J).

<!-- add entries below -->

## 2026-12-13 · Phil · Claude (Claude Code), continued
- **Asked:** "Explain the theory behind what we've done and what we're doing next." Claude read Kendon & Tregenna (quant-ph/0209005) and the walks lecture slides before answering.
- **What changed because of it:** K&T Sec. V says that on even cycles *coin* dephasing only gives a constant-factor gain (min near p ≈ 2/N, still ~N²), while *position* dephasing near p ≈ 16/N² gives mixing time ∝ N. The lecture's two-site model also dephases in the site basis. So we added position dephasing as a second mode, since it is the closer analogue of the lecture's κ = 4J question. We also added K&T's time-averaged mixing definition, so we can compare with them directly.
- **Asked:** "Add position dephasing as a mode, plus a time-averaged mixing metric, and verify both."
- **Verification:**
  1. Position dephasing is implemented two independent ways: in Aer as a random Z-string on the position qubits, and in numpy as projectors. They agree to ~1e-13 for N = 4–32.
  2. The coin mode is unchanged (regression check ~1e-14).
  3. The time-averaged classical mixing time matches K&T's formula N²/16ε to within ~5% (N = 8: 88 vs 80; 16: 334 vs 320; 32: 1317 vs 1280).
- **Convention to state in the report:** K&T's TVD (their eq. 5) has no factor ½, so their ε = 0.05 is our ε = 0.025.
- **TODO (us):** our p* for position dephasing (0.07 at N = 16) is near K&T's 16/N² = 0.0625 but not identical, and our p grid is coarse. Report it as "consistent with the trend", not as a precise match.

## 2026-12-13 · Phil · Claude (Claude Code), restructuring
- **Asked:** "Reform the project into an ipynb style", then "delete the py scripts and keep just the notebook".
- **Done:** all code (model, numpy cross-check, metrics, sweep, analysis) now lives in `final_project.ipynb`. The scripts named in earlier entries (`qwalk.py`, `sweep.py`, `sweep_position.py`, `analysis.py`, `analysis_modes.py`) were removed; their logic is in the notebook.
- **Verification:** the notebook re-runs all checks (Aer vs numpy ~1e-13 in both modes; p = 1 equals classical; N = 4 by hand). It also reproduces the saved script-generated data (coin N = 16: bit-identical; position N = 8: 2e-14). Its mixing-time tables match the earlier script output.

## 2026-12-13 · Phil · Claude (Claude Code), report drafting
- **Asked:** "Start drafting the report outline", then "start drafting the methods and results sections", then "suggest 1–2 h tasks for my partner and draft a catch-up briefing".
- **Used:** Claude drafted an outline/progress doc, a Methods & Results draft, and a partner briefing (Claude Docs). Before drafting, it recomputed every number the text cites from the saved results: speedup vs ε, decay rates, fitted exponents, and runs that don't mix within T. Two of these changed the text: position dephasing at N = 8 also loses its advantage at ε ≤ 0.03, and the decay rate is proportional to p at small p only at N = 16.
- **TODO (us):** read the Methods & Results draft against the notebook outputs and rewrite it in our own words before it goes into the report. The K&T comparison (exponents and p*) and the two-site analogy are the claims to check most carefully.

## 2026-12-13 · Phil · Claude (Claude Code), run-length / threshold check (coin dephasing)
- **Asked:** "Can we run tests to check this 2048 cap effect? I want to investigate this." Context: a quick N = 64 numpy run gave coin dephasing a 3–4× speedup, versus ~1.6× at N ≤ 32. Claude's first guess was that the T ≤ 2048 cap hid slow-but-fast-eventually runs.
- **Test:** numpy model (verified against Aer), coin mode, N = 8, 16, 32, 64, T = 32768, 30 p values from 3e-4 to 1. We re-scored each run as if truncated at T = 2048 ... 32768. That is exact, because the walk is causal: the first T steps don't depend on how long the run continues.
- **Result (the first guess was wrong):**
  1. For N ≤ 32 the best speedup and p* are *identical* at every T from 2048 to 32768, and allowing p < 0.01 changes nothing. Our notebook's coin results are robust to both the cap and the grid.
  2. The time-averaged N = 64 "4.3× at p = 0.004" is a **threshold artifact**. The noiseless walk's time-averaged TVD plateaus at 0.042, 0.066, 0.045, 0.026 for N = 8, 16, 32, 64. At N = 64 the plateau is almost exactly our ε = 0.025, so a tiny amount of dephasing pushes it under ε without really mixing anything. For ε well below the plateau (ε = 0.0125), the coin speedup is a flat 1.5–1.7× for all N including 64. When ε is above the plateau, the "speedup" explodes at tiny p (N = 32, ε = 0.05: 4.4×; N = 64: 12.9×).
  3. The instantaneous N = 64 speedup (3.25× at ε = 0.1) is real but threshold-sensitive. The TVD at p* is 0.0993 at the crossing, and the speedup is 1.8× at ε = 0.05 and 6.2× at ε = 0.2. This is the same "rough mixing only" effect as before, and it grows with N at loose ε.
- **What we take from it:** report the coin speedup as about 1.6× (time-averaged, ε below the noiseless plateau). State the rule that ε must be well below the unitary walk's time-averaged TVD plateau, and that this holds for our ε = 0.025 at N ≤ 32 but not at N = 64. Scripts and data: scratch only (`cap_test/run.py`, `analyze.py`), not in the repo.

## 2026-12-16 · Phil · Claude (Claude Code), threshold check rebuilt in the notebook
- **Asked:** rebuild the Dec 13 run-length/threshold check inside the notebook so that the N = 64 claim rests on public code. The scratch scripts were never saved. Also export Fig. 1.
- **Done:**
  - Added notebook §6.6 with `numpy_walk_fast`, a structured O(N²)-per-step version of the numpy model, and the long runs (N = 8–64, T = 32768, 30 p values from 3e-4 to 1). Summary is saved to `results/coin_long.npz`; new figure `figures/nb_coin_threshold.png`.
  - Fig. 1 is now saved as `figures/nb_circuit.png`, with barriers marking where each dephasing channel goes.
  - Updated §7.
- **Verification:**
  1. `numpy_walk_fast` agrees with `numpy_walk` to within 2e-15 (both modes, N = 8–64). The first version had a wrong roll axis and disagreed by ~0.7, so the check caught a real bug.
  2. The re-run reproduces every number in the Dec 13 entry: plateaus 0.042, 0.066, 0.045, 0.026; 4.3× at N = 64 for ε = 0.025; 1.5–1.7× for ε = 0.0125; 12.9× for ε = 0.05.
  3. The whole notebook was re-executed top to bottom. All checks pass, and Table 1 and the five existing figures are unchanged (the figure files are byte-identical).
