# challenge_07 — "Hydra" — Official Writeup

**Category:** Crypto · **Difficulty:** Insane
**Real flag:** `L3m0n{d71d74b46b36f743f4e96778582f2706}`

## Given files
`captures.txt` (four RSA captures across three keys) and `relay_notes.txt` (a
"reconstruction" note tying two of them together).

## Step 1 — Capture ALPHA: the cube-root bait
`e_a = 3` with a small modulus relative to the plaintext cubed means no modular
reduction occurs — `c_a` is literally `m_a**3`. A plain integer cube root
recovers it:
```python
m_a = iroot(c_a, 3)   # -> L3m0n{fec168a6510362a599c3ada8cccf22dc}
```
This is **checkpoint alpha** — not the flag.

## Step 2 — Capture BETA: Wiener's attack
`e_b` looks enormous and "safe", but the corresponding private exponent `d_b`
is abnormally small (`d_b < n_b**0.25/3`). This is the exact precondition for
**Wiener's continued-fraction attack**: expand `e_b/n_b` as a continued
fraction, test each convergent `d` as a candidate private exponent by checking
whether `(e*d-1)/k` yields an integer `phi` whose implied `p,q` are integers.
```python
d_b = wiener(e_b, n_b)
m_b = pow(c_b, d_b, n_b)   # -> L3m0n{41e82fe404d9c18752aae84b8b5a132a}
```
This is **checkpoint beta** — also not the flag.

## Step 3 — Spot the real structure: GAMMA and DELTA share a modulus
Looking at all four captures, GAMMA and DELTA use the **same `n`** with two
different, coprime exponents (`65537` and `65539`). This is the textbook
**common-modulus attack** setup: the same plaintext was encrypted twice under
the same `n`.

```python
g, u, v = egcd(e1, e2)          # u*e1 + v*e2 = 1
m = (pow(c1, u, n) * pow(pow(c2, -1, n), -v, n)) % n
```
(one of `u, v` is negative — handle via modular inverse before exponentiating.)

```
L3m0n{d71d74b46b36f743f4e96778582f2706}
```

## Why the notes are a trap
`relay_notes.txt` tells you to byte-reverse ALPHA, verify against BETA, and if
rejected XOR them and restart from ALPHA — a closed loop between two decoys
with no exit. It never mentions GAMMA/DELTA at all. Submitting any
transformation of ALPHA/BETA will always be rejected; the real flag comes from
recognizing the repeated modulus and applying common-modulus recovery instead.

## Running the full reference solver
```
cd sol && python3 solve.py
# [ALPHA  cube-root ] -> b'L3m0n{fec168a6510362a599c3ada8cccf22dc}'   <- decoy
# [BETA   Wiener    ] -> b'L3m0n{41e82fe404d9c18752aae84b8b5a132a}'   <- decoy
# [GAMMA+DELTA common-mod] -> b'L3m0n{d71d74b46b36f743f4e96778582f2706}'  <- REAL FLAG
```
