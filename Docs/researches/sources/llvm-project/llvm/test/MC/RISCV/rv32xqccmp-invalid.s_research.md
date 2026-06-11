# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32xqccmp-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32xqccmp-invalid.s`
Negative Qualcomm compressed-compare/push-pop test for `xqccmp`, covering bad operand classes for `qc.cm.mvsa01`/`qc.cm.mva01s`, invalid register lists, required `s0` presence for `pushfp`, and stack-adjustment range/alignment rules. It is effectively a spec conformance suite for complex list operands; risk is high sensitivity to diagnostic phrasing.
