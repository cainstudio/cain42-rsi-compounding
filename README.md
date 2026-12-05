> **CAIN-42 = decision-grade compounding in constructed worlds.** Adaptation speed under stochastic shifts and sample efficiency at matched compute are decision-grade; open-ended synthesis and independent reproduction are not established.

# CAIN-42 — RSI compounding evidence index

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

This index is for independent RSI researchers. It separates **decision-grade** results from **unresolved** ones and states exactly what each experiment controls.

## Established (constructed worlds)

| Result | Design | Effect | 95% CI | MDE80 | Status |
|---|---|---|---|---|---|
| **KSR-48** stochastic adaptation | Hidden-Markov regimes, 1 blind mission/block, 36 salts | CHAIN − RESET blind regret **−0.3089** | [−0.3372, −0.2805] | 0.0405 | **decision-grade** |
| **KSR-49** sample efficiency | matched 1-probe budget, 24 salts | CHAIN − FIXED **−0.5131** | [−0.5298, −0.4964] | 0.0239 | **decision-grade** |

KSR-48 controls: RESET clears the archive every shift; FIXED never adapts; oracle is per-mission best. CHAIN prediction accuracy 0.727; early→late blind regret 0.247→0.147; controls flat ~0.50.
KSR-49 controls: every arm gets the same one signature probe per mission; CHAIN reuses an inherited signature→kind archive; FIXED chooses operator 0; RESET guesses.

## Unresolved

**KSR-50 / #1 open-ended synthesis.** KSR-49 program synthesis reports CHAIN − FIXED **+0.1045** (CI [0.0800, 0.1289], MDE 0.0349) as CONFIRMED. KSR-50 reports `chain_minus_best_fixed = +0.1457` but a verdict of `CHAIN_WORSE_THAN_BEST_FIXED`, and KSR-50 library synthesis is underpowered (−0.0469, MDE 0.4284). The baseline/sign definitions must be reconciled on one sealed protocol, and the 12-seed run completed, before #1 is called passed.

## Limits

- All worlds are constructed; no cross-domain claim.
- No independent reproduction (G7 BLOCKED).
- Do not cite KSR-44 as 26/26: its raw file was overwritten after sealing (25/26); see the negative-lineage repo.
- Cryptographic seals prove integrity, not scientific truth.

## Evidence map

- `cain42-compounding-chain` — KSR-46/47/48/49/50 raw JSON, reports, scripts
- `cain42-evidence-ksr48-hmm` — stochastic adaptation
- `cain42-evidence-ksr49-sample-efficiency` — matched-compute sample efficiency
- `cain42-evidence-ksr50-synthesis` — synthesis (unresolved)
- `cain42-negative-lineage` — preserved failures and the KSR-44 incident
- `cain42-compound-engine` — engine code

## Reproduction

```bash
python3 scripts/ksr48/hmm_regime.py
python3 scripts/ksr47/nonstationary.py
# KSR-49 sample-efficiency and KSR-50 synthesis: see the evidence repos
```

Report every result as pass, tie, or loss. Preserve failures.

## Citation

CAIN-42 / FIRME AI CORPORATION, *RSI compounding evidence index*, 2026-12-05.

## 2026-12-05 — Day statement

> Today CAIN-42 produced its first decision-grade evidence that its improvement process can itself compound — adaptation speed under stochastic shifts, and sample efficiency at matched compute — while open-ended synthesis and independent reproduction remain unproven.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.**
