# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld3q.s`
Positive encoding test for `ld3q {zA.q-zC.q}` with register-offset and `mul vl` addressing, including wraparound tuple cases. It checks exact bytes, gating, objdump, and unknown decoding.

Integration role: exact-byte coverage for 3-register quad tuple loads. Study note: the disassembler collapses consecutive tuples to range syntax when possible.
