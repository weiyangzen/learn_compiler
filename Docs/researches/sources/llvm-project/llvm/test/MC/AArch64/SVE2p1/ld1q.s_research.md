# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q.s`
Positive encoding test for `ld1q {zN.q}, p?/z, [zM.d, xK]` and `[zM.d]`. It verifies exact bytes, disassembly, unknown decoding without `+sve2p1`, and raw-byte round-trip.

Integration role: MC coverage for vector-base quad loads. Study note: the address base lives in a `z*.d` vector register, which is the key semantic difference from ordinary loads.
