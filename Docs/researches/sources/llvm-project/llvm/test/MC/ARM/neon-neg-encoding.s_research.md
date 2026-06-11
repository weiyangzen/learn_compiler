# Research: sources/llvm-project/llvm/test/MC/ARM/neon-neg-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-neg-encoding.s`
Purpose: focused unary encoding test for `vneg` and saturating `vqneg` over signed integer and `f32` types on `d` and `q` registers. Important symbols/config: single `RUN`; checks confirm distinct encodings for element widths and register classes while preserving simple canonical syntax. Dependencies/integration: small but direct coverage of unary NEON data-processing opcodes in the assembler. Risks/study notes: narrow scope means it is good as a stable regression sentinel, but it does not probe aliasing or diagnostics.
