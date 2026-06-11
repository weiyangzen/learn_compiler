# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1d.s`
Purpose: positive encoding coverage for `stnt1d`. Symbols/config: enabled by `+sme2` or `+sve2p1`; tests 2-/4-vector lists with register-offset `lsl #3`, base-only, and `mul vl` addressing. Deps/integration: encode/decode and feature gating coverage. Risks/study: useful for seeing how NT and temporal `st1d` differ only in opcode bits, not operand grammar.
