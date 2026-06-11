# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/insr.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/insr.s`
Purpose: positive encode/decode coverage for `insr` with both GPR and SIMD scalar sources across `.b/.h/.s/.d`, plus legal unpredicated MOVPRFX. Important symbols: `w0/x0`, `wzr/xzr`, `b31/h31/s31/d31`, and exact opcode differences between GPR vs FP/SIMD source classes. Integration role: regression guard for mixed-source operand decoding and printing. Risks/study notes: easy place for parser ambiguity bugs because two source-register namespaces are accepted.
