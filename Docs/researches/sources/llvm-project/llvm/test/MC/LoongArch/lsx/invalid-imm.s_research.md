# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/invalid-imm.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/invalid-imm.s`
Diagnostic test for out-of-range LSX immediates over many instruction families and width-specific encodings. Its purpose is backend operand validation, error-text stability, and exact range messages; study note: this is the best reference in the subset for how LSX immediate classes (`uimm1..uimm8`, `simm*`, scaled offsets) map to instruction groups.
