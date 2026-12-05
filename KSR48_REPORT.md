# KSR-48 — stochastic recurrence (hidden Markov regimes)

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

## Design
Six hidden regimes follow a Markov chain (persistence 0.80, off-diagonal 0.04).
Each block has one **blind** mission with no signature, followed by five observed
missions. On the blind mission the chain must predict the next regime from learned
transition counts; RESET has no transition model and guesses; FIXED always uses
operator 0. Matched compute: same missions, same exploration, one blind mission per block.

## Result (36 salts, 24 blocks x 6 missions = 5,184 missions/arm)

| Arm | Mean regret | Blind regret | Blind prediction accuracy | Early blind | Late blind |
|---|---:|---:|---:|---:|---:|
| **CHAIN** | 0.107703 | **0.189549** | **0.726852** | 0.247051 | **0.146855** |
| RESET | 0.499494 | 0.498402 | — | 0.49503 | 0.482905 |
| BEST_FIXED | 0.522977 | 0.522489 | — | 0.522773 | 0.519698 |

CHAIN − RESET blind regret: **-0.308854**, 95% CI
**[-0.337238, -0.280469]**, MDE80 **0.040549**
→ **decision-grade** (MDE <= 0.05).

CHAIN's blind regret improves early→late (0.247051 →
0.146855) while RESET and FIXED stay flat.

## What this establishes
The stronger version of the non-stationary result: the recurrence is stochastic, and
the chain learns transition probabilities. It adapts faster after hidden shifts than
RESET or a fixed operator, at matched compute, without adding an operator.

## Limits
Constructed HMM world; blind mission is 1/6 of missions; no external reproduction.
The late-window contrast alone has MDE 0.063614,
so the pooled blind contrast is the decision-grade claim.
