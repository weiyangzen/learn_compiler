# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1h.s`
Purpose: positive encoding coverage for `st1h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; valid register-offset form uses `lsl #1`, plus base-only and `mul vl` cases for 2- and 4-vector lists. Deps/integration: assembler/disassembler round-trip for halfword structured stores. Risks/study: easy source for checking how element size affects shift amount.
