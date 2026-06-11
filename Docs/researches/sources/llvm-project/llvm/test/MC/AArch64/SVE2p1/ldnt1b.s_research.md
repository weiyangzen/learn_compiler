# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1b.s`
Positive encoding file for `ldnt1b` in x2/x4 list forms with register-offset and `mul vl` addressing. It checks bytes, disassembly, feature gating, and unknown decoding.

Integration role: exact-byte regression coverage for non-temporal byte structured loads. Study note: compare with `ld1b.s` to see opcode differences while syntax remains identical.
