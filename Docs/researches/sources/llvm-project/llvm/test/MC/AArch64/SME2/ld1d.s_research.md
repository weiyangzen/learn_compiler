# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1d.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1d.s`
This is the `ld1d` analogue of `ld1b.s`, with register offsets scaled by `lsl #3` and the same pair/quad destination grouping patterns. It proves both register-offset and `mul vl` immediate forms, plus canonical disassembly and unknown decoding. The study note here is that element width affects only the addressing scale and opcode fields, while the SME2 multi-vector grouping grammar stays the same.
