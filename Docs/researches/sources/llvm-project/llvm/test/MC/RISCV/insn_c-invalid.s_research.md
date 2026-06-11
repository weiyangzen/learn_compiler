# Research: sources/llvm-project/llvm/test/MC/RISCV/insn_c-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn_c-invalid.s`
Negative tests for compressed `.insn` forms under `+c`. It checks `ci/cr/ciw` operand count, opcode and funct field ranges, immediate limits, unknown compressed format tags, and rejection of oversized raw encodings; the integration point is the compressed-instruction parser, and the biggest risk is exact diagnostic wording drifting.
