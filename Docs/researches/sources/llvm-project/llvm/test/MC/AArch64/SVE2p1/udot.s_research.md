# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot.s`
Purpose: positive encoding coverage for `udot`. Symbols/config: feature gate `+sme2` or `+sve2p1`; includes `movprfx`-preceded and plain forms, with indexed `z?.h[imm]` and full-vector operands. Deps/integration: encode/decode regression for unsigned dot products. Risks/study: byte differences versus `sdot.s` isolate signed/unsigned opcode bits.
