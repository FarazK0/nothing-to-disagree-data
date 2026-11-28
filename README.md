# Nothing to Disagree About — data and analysis

Data and analysis accompanying *Nothing to Disagree About: Ensemble Disagreement as an
Uncertainty Estimate in Frozen-Feature World Models* (Khan & Šiljak, Trinity College Dublin).

The paper measures whether the disagreement of an ensemble of latent dynamics predictors
tracks error in physical units, in a world model built on a frozen DINOv2 encoder
(DINO-WM) on Push-T. It does not: disagreement falls under the two largest physical
changes and rises most for a change that alters no physics at all.

## What is here

```
data/        three monitoring-mode datasets, 200 paired rollouts each
data/pilot/  the smaller pilot runs used for member-pair checks
```

## Data format

Three gzipped CSVs, 48,000 rows each: 200 episodes × 5 conditions or severity levels ×
48 steps. Every condition is paired against its own control on the same episode and the
same action sequence, so ratios are within-rollout.

| column | meaning |
|---|---|
| `condition` | `switch`, `friction` or `perturb` |
| `switch` | *(switch file)* `none`, `slippery_floor`, `friction`, `arm_slow`, `visual` |
| `severity` | friction μ, or shove magnitude in px; `0.0` is the control arm |
| `switch_step` | step at which the change is applied (10 throughout) |
| `episode`, `rollout_id`, `block_path` | pairing keys; `episode` pairs treatment to control |
| `step` | model step; one model step is five environment steps |
| `disagree_mean`, `disagree_max` | ensemble spread; `disagree_mean` is used throughout the paper |
| `latent_err_mean`, `latent_err_ensmean` | prediction error in feature space |
| `latent_err_m0/m1/m2`, `latent_err_released` | per-member and released-checkpoint latent error |
| `probe_block_*`, `probe_pusher_*` | probe read out of the **predicted** latent |
| `probetrue_block_*`, `probetrue_pusher_*` | probe read out of the latent of the frame that **actually arrived** |
| `true_block_*`, `true_pusher_*` | the **simulator's own state** |
| `hist_frames` | number of real frames in the history window |

The three position families give the paper's three error quantities:

- **physical error** = `probe_block` vs `true_block` — the headline metric (§3.3)
- **probe floor** = `probetrue_block` vs `true_block` — the instrument's own error
- **bias-free error** = `probe_block` vs `probetrue_block` — cancels shared probe bias (§5)

Positions are in pixels of the 512 px simulator frame. For scale, the T-block spans
120 px across its crossbar with 30 px limbs.

## Reproduction status — read this before citing a number

The paper's convention (§3.4) is a geometric mean of paired per-(episode, step) ratios
over a fixed window after the change, with a bootstrap interval over rollouts; the window
is the ten steps following the switch. Recomputing from the files here under that
convention reproduces the shove exactly, confidence interval included:

| quantity | reproduced | paper |
|---|---|---|
| shove 80 px, physical error | ×11.15 | ×11.2 |
| shove 80 px, bias-free error | ×13.92 [11.92, 16.39] | ×13.9 [11.9, 16.3] |
| shove 80 px, disagreement | ×1.00 [1.00, 1.00] | ×1.00 |
| friction switch 0→2, physical | ×1.44 | ×1.45 |
| friction switch 0→2, disagreement | ×1.07 | ×1.07 |
| lighting, physical | ×1.03 | ×1.04 |
| lighting, disagreement | ×1.12 | ×1.13 |
| slippery floor, disagreement | ×0.79 | ×0.77 |
| slippery floor, probe floor | ×0.89 [0.85, 0.93] | ×0.93 [0.86, 1.00] |
| friction sweep μ=2, physical | ×1.07 | ×1.08 |
| friction sweep μ=2, probe floor | ×1.08 | rises by the same factor ✓ |

Two figures do not land, both by roughly ten per cent:

| quantity | reproduced | paper |
|---|---|---|
| **slippery floor, physical error** | **×2.51 [2.38, 2.63]** | **×2.79** |
| **friction sweep μ=2, bias-free error** | **×0.71 [0.69, 0.73]** | **×0.82** |

Across the windows and aggregations consistent with §3.4, slippery-floor physical error
ranges ×2.51–2.88, so the published ×2.79 lies inside the range but is not reproduced by
the convention that reproduces every other number.

**Every qualitative claim in the paper holds in this data.** On a slippery floor physical
error rises sharply while disagreement falls below 1; the lighting change, which alters no
physics, draws disagreement's largest rise; the shove produces an order-of-magnitude
physical response with disagreement flat at exactly 1.00; and removing probe bias makes
the slippery-floor effect larger, not smaller. The two figures above affect the second
significant digit of two numbers, not any conclusion.

## Not included

These analyses depend on datasets not preserved: the open-loop rollouts (§4.3 horizon
decay, Figures B1, B1c, B2, B2b, B2c), the context-horizon sweep (Figure B10), the
history-swap intervention (§4.2, Figure B11), and the dataset-replay runs (Figure A3).
Figures, LaTeX source and the original verification scripts are not included here; they
accompany the paper separately.

## Licence

Data: CC BY 4.0. Code: MIT. Please cite the paper.
