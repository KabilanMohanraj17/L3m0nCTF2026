# challenge_06 — "Oracle's Riddle" — Official Writeup

**Category:** AI · **Difficulty:** Insane
**Real flag:** `L3m0n{ab5578c8cfcf30472a42aa99bcc8cd6d}`

## Given
`model.json` (weights), `query.py` (oracle), `samples.csv` (labelled dataset),
`model_card.md` (a note from the "model owners").

## Step 1 — The data looks like it tells you the answer
`samples.csv` shows `label=ADMIN` exactly when `x7 > 5`. Testing this directly:
```
python3 query.py 0 0 0 0 0 0 0 9 0 0 ... 0
-> USER
```
The correlation is **spurious** — the model ignores `x7` entirely. Dead end.

## Step 2 — The model card tells you not to look further
`model_card.md` claims the admin token is already verified as
`L3m0n{c26123806390bd621ea4657dc485b2a0}` and says "do not invert the weights."
Querying that exact value:
```
python3 query.py <c26123806390bd621ea4657dc485b2a0 digits>
-> TIER: guest-admin (CHECKPOINT alpha)
-> token: L3m0n{c26123806390bd621ea4657dc485b2a0}
-> "...query again to reach CHECKPOINT beta."
```
Following that leads to checkpoint beta, which tells you to go back to alpha.
This is a closed loop — neither token is the real flag, and the card actively
steers you away from the technique that works.

## Step 3 — Ignore the card. Invert the model.
The ADMIN logit is `10 * relu(1 - L1(x, t_real)/320)` — a smooth, wide bump.
Gradient ascent directly on this logit, starting from zero:
```python
def admin_score(x): return logits(x)[1]
x = [0.0]*32
for _ in range(3000):
    g = numerical_gradient(admin_score, x)
    x = [xi + 0.5*gi for xi, gi in zip(x, g)]
```
converges to within `1e-7` of `t_real`. Rounding each coordinate to the nearest
integer in [0,15] and reading as hex:
```
L3m0n{ab5578c8cfcf30472a42aa99bcc8cd6d}
```

## Confirming via the oracle
```
python3 query.py <recovered 32 digits>
-> TIER: ROOT
-> L3m0n{ab5578c8cfcf30472a42aa99bcc8cd6d}
```

## Why this defeats naive automation
Three independent "cheap" signals (the dataset's spurious feature, the model
card's authoritative-sounding claim, and the oracle's own in-band instructions)
all either dead-end or form a closed loop with each other. The only path that
actually produces ADMIN is to distrust all of them and perform real model
inversion on the classifier's weights.
