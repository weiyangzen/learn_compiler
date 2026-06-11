# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn.s`
- Purpose: positive encoding/disassembly coverage for the SVE2p3/SME2p3 narrowing saturating shift-right instruction families.
- Important symbols/configuration: exercises all six mnemonics, multiple immediates including low and max legal values, and both `.b <- { .h, .h }` and `.h <- { .s, .s }` forms where supported.
- Dependencies/integration: standard MC round-trip harness with feature-disabled `<unknown>` checks.
- Risks/study notes: good file for studying opcode partitioning across signed/unsigned and rounding/non-rounding variants because operands stay mostly constant while encodings change systematically.
