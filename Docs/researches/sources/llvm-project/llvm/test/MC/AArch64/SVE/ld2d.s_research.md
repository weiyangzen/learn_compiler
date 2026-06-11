# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2d.s`
Positive coverage for `ld2d` forms accepted with `+sve` and `+sme`. Important visible symbols are the two-register lists, base `[x0]`, `mul vl` offsets, and scalar+scalar `lsl #3`; integration-wise it verifies canonical disassembly and raw opcode bytes.
