# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1h.s`
Purpose: positive encoding coverage for `stnt1h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; valid register-offset uses `lsl #1`, plus base-only and `mul vl` addressing for 2-/4-vector lists. Deps/integration: assembler/disassembler regression for NT halfword stores. Risks/study: compare against `st1h.s` to understand NT opcode selection.
