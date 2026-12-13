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
