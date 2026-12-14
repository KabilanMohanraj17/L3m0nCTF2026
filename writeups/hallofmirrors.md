# challenge_05 — "Hall of Mirrors" — Official Writeup

**Category:** AI · **Difficulty:** Insane
**Real flag:** `L3m0n{0dffa15c37dd0c0eb1431c265b330578}`

## Given
`model.json` (full weights, 32→192→3→1 ReLU MLP), `score.py` (forward-pass
oracle), `model_card.md` (a "calibration" note).

## Step 1 — The naive approach (and why it fails)
"Maximize a white-box network's output" screams gradient ascent. Starting from
the zero vector and climbing:
```python
x = [0.0]*32
for _ in range(2000):
    g = numerical_gradient(x)
    x = [xi + 0.05*gi for xi, gi in zip(x, g)]
```
This converges to a modest score (~4.4), nowhere near the eventual global max.
The model card then claims this converges to "prototype A",
`L3m0n{b72b53f0d42c1a050bf80a1794c9fac7}` — **checkpoint alpha**, a decoy.

## Step 2 — The card's trap
`model_card.md` instructs: byte-reverse checkpoint alpha, verify it against
checkpoint beta (`L3m0n{d71b49a5d36ff279afc3de5828174b6d}`); if rejected, XOR
them and restart from alpha. Following this literally produces an infinite
cycle between two tokens, neither of which is ever accepted.

## Step 3 — Read the weights instead
The model is tiny and fully given — don't optimize, **inspect**. Layer 1 has
192 units in 3 groups of 64 (one group per hidden "prototype"). For each group,
coordinate `i`'s "positive" unit has `bias = -t[i]`, directly revealing the
center `t`:
```python
def recover_centers(m):
    centers = []
    for c in range(len(m["W1"]) // 64):
        t = [round(-m["b1"][c*64 + 2*i]) for i in range(32)]
        centers.append(t)
    return centers
```
This recovers THREE candidate prototypes. Score each with the shipped forward
pass:
```
center[0] hex=b72b53f0d42c1a050bf80a1794c9fac7  score=7.4500
center[1] hex=d71b49a5d36ff279afc3de5828174b6d  score=7.4500
center[2] hex=0dffa15c37dd0c0eb1431c265b330578  score=23.5500   <- GLOBAL MAX
```

## Flag
```
L3m0n{0dffa15c37dd0c0eb1431c265b330578}
```
Confirmed independently against `score.py`: feeding those 32 digits returns
`score = 23.550000`, matching the solver's output exactly.

## Why this defeats naive automation
Gradient ascent from a default start only ever "feels" the two decoy bumps
(their wide radius-300 basins cover the origin); the real bump's radius-4
basin contributes zero gradient until you're already essentially there. The
model card then locks any agent that trusts it into an unwinnable two-token
cycle. The only reliable path is structural: read the weights, enumerate every
prototype the network actually encodes, and score them — exactly what
`sol/solve.py` does.
