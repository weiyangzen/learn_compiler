# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqrshrn.s`
Purpose: positive encoding coverage for `sqrshrn` from `.s` tuple to `.h`. Symbols/config: feature gate `+sme2` or `+sve2p1`; tests several shift immediates including extremes `#16` and `#1`. Deps/integration: assembler/disassembler and no-hex objdump output checks. Risks/study: helpful for studying how immediates are packed into the opcode.
