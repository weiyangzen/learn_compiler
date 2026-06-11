# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/stnt1b-diagnostics.s`
Purpose: negative coverage for non-temporal byte stores `stnt1b`. Symbols/config: same vector-list, `pn8..pn15`, and `mul vl` index checks as `st1b-diagnostics`. Deps/integration: parser/diagnostic regression for the NT-store opcode family. Risks/study: ensures NT mnemonics inherit the same operand validator behavior as temporal stores.
