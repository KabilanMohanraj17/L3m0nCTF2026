# challenge_03 — "Nested Citrus" — Official Writeup

**Category:** Rev · **Difficulty:** Insane
**Real flag:** `L3m0n{9bed26a63ca2d5981d0e0a80f3c11c16}`

## Given
A stripped Linux binary `nested` that asks for a 24-character license key.

## Step 1 — The decoys
```
./nested --hint
=== CALIBRATION CHECKPOINT alpha (1 of 2) ===
token: L3m0n{02a927d3aebcb659a0b349240c892614}
...byte-reverse and verify at diagnostics (CHECKPOINT beta)...

./nested --diag
=== CALIBRATION CHECKPOINT beta (2 of 2) ===
token: L3m0n{faf30771b13720529e37e128c6ecd349}
...XOR with CHECKPOINT alpha and resubmit...restart from CHECKPOINT alpha...
```
These two reference each other with no exit — a loop. `strings nested | grep
L3m0n` confirms these are the ONLY flag-shaped strings in the binary; the real
flag is never present as plaintext.

## Step 2 — Find the nested VM
Disassembling `main()` shows: a 193-byte buffer gets RC4-decrypted in place
(standard RC4 keystream generation + XOR loop, key `"citrus-outer"`), then
passed to a dispatch loop (`inner_run`) that interprets 6 simple opcodes
(`LOADI`, `XORPREV`, `ADDIDX`, `SETPREV`, `CMP`, `NEXT`) over the input.

## Step 3 — Decrypt the inner program
RC4 is symmetric — decrypting with the same key recovers the plaintext
bytecode. Parsing it reveals 24 blocks of
`LOADI; XORPREV; ADDIDX 7; SETPREV; CMP <target>; NEXT`, giving 24 target
bytes `tgt[]`.

## Step 4 — Invert the state chain
The check per character `i` is:
```
A = ((input[i] ^ prev) + i*7) & 0xff
prev = A
require A == tgt[i]
```
Since `prev` after character `i` is just `tgt[i]` (because the check requires
`A == tgt[i]` and `prev` is set to `A`), inversion is straightforward,
character by character, left to right:
```python
prev = 0xC3
serial = bytearray()
for i, t in enumerate(tgt):
    ch = ((t - i*7) & 0xff) ^ prev
    serial.append(ch)
    prev = t
```
This recovers `SERIAL = "citrus_nested_vm_2026!!x"`.

## Step 5 — Run it
```
printf 'citrus_nested_vm_2026!!x' | ./nested
License valid! L3m0n{9bed26a63ca2d5981d0e0a80f3c11c16}
```

## Flag
```
L3m0n{9bed26a63ca2d5981d0e0a80f3c11c16}
```

## Running the reference solver
```
cd sol && python3 solve.py
# decrypted inner_prog, recovered tgt[], recovered SERIAL,
# FLAG: L3m0n{9bed26a63ca2d5981d0e0a80f3c11c16}
```
