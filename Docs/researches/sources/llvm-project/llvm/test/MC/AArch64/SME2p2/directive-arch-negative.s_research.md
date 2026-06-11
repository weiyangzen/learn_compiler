# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch-negative.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-arch-negative.s`
- Purpose: verifies `.arch ... +feature` followed by `.arch ... +nofeature` actually disables SME2p2/TMOP/MOP4 instructions.
- Key coverage: uses one representative instruction each for `sme2p2`, `sme-tmop`, and `sme-mop4`.
- Integration role: tests assembler feature-state transitions driven by `.arch`.
- Risks/study notes: failure mode is diagnostic-based, so this guards parser state rather than encoding logic.
