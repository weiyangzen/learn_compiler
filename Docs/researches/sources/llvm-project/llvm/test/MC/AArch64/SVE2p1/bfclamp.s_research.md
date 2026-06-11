# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp.s`
Positive encoding/feature test for `bfclamp`, including a preceding `movprfx z23, z31` example and regular `.h` register forms. Depends on `+sve-b16b16` with `+sve2` or `+sme2`.

Integration role: encoding-table coverage for a simple ternary BF16 instruction. Study note: this file is a good minimal reference for the plain non-predicated BF16 syntax.
