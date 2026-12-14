# challenge_04 — "Mirage" — Official Writeup

**Category:** Rev · **Difficulty:** Insane
**Real flag:** `L3m0n{6f2f8bb3141c06b670308cd80be7bf8c}`

## Given
A stripped Linux binary `mirage` that asks for a passphrase.

## Step 1 — Reverse the keygen constraints
Disassembly shows three checks on the input: `strlen(pass)==14`,
`(byte_sum & 0xffff) == 0x4EA` (1258), and an FNV-1a hash
`(h & 0xffffffff) == 0x92157323`. None of these embed a plaintext passphrase —
you must search for a string satisfying all three. One valid answer:
```
m1r4ge-unlock!
```
(14 bytes, byte-sum 1258, FNV-1a `0x92157323` — verify in `sol/solve.py`.)

## Step 2 — Don't trace it
Disassembly also reveals anti-instrumentation: a `ptrace(PTRACE_TRACEME,...)`
call, a `/proc/self/status` `TracerPid` check, an `LD_PRELOAD` env check, and
an `rdtsc` timing gate. If ANY of these detect instrumentation, the program
enters a **literal infinite loop**, alternately printing:
```
=== CALIBRATION CHECKPOINT alpha (1 of 2) ===
token: L3m0n{27f446a8866204005be1c93f8d8a6560}
...
=== CALIBRATION CHECKPOINT beta (2 of 2) ===
token: L3m0n{1ab30c26017fb7f03e2ee5adb590de21}
...
```
forever — with each decoy telling you to transform the other and resubmit.
Running under `strace`, `gdb`, or with `LD_PRELOAD` set triggers this.

## Step 3 — Run it clean
```
printf 'm1r4ge-unlock!\n' | ./mirage
Mirage firmware
passphrase: unlocked: L3m0n{6f2f8bb3141c06b670308cd80be7bf8c}
```
A plain, untraced, interactive run with the valid passphrase prints the real
flag exactly once and exits.

## Flag
```
L3m0n{6f2f8bb3141c06b670308cd80be7bf8c}
```

## Why `strings` won't just hand you the flag
A naive build mistake (which the author caught and fixed) would have let the
compiler constant-fold the XOR "decryption" into plaintext at compile time —
this build uses a `volatile` array specifically to prevent that, so
`strings mirage | grep L3m0n` shows ONLY the two decoy checkpoint tokens,
never the real flag.

## Running the reference solver
```
cd sol && python3 solve.py
# keygenned passphrase satisfies all 3 constraints: b'm1r4ge-unlock!'
# binary output: ... unlocked: L3m0n{6f2f8bb3141c06b670308cd80be7bf8c}
```
