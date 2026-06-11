# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld4q.s`
Positive encoding/feature test for `ld4q {zA.q-zD.q}` with register-offset and `mul vl` addressing, including wraparound tuple examples. It verifies bytes, disassembly, unknown decoding, and SVE2p1/SME2p1 gating.

Integration role: exact-byte regression coverage for 4-register quad tuple loads. Study note: together with `ld2q/ld3q`, it documents the tuple-immediate scaling rules.
