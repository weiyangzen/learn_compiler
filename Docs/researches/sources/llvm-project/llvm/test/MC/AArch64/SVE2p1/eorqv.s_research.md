# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/eorqv.s`
Positive encoding/feature test for `eorqv` across all supported element sizes. It verifies bytes, objdump output, unknown decoding when disabled, and re-encoding stability.

Integration role: exact-byte regression test for XOR reduction. Study note: comparing `andqv.s` and `eorqv.s` is a clean way to study this opcode subgroup.
