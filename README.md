# Nothing to Disagree About — Data 

Data and analysis accompanying Nothing to Disagree About: Ensemble Disagreement as an
Uncertainty Estimate in Frozen-Feature World Models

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

Three, 48,000 rows each: 200 episodes × 5 conditions or severity levels ×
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

