# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu-negative.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu-negative.s`
- Purpose: negative `.cpu` feature-toggle test.
- Key coverage: `.cpu generic+feature` then `.cpu generic+nofeature` must forbid one instruction per feature family.
- Integration role: validates CPU-string feature state reset behavior.
- Risks/study notes: useful to compare with `.arch`/`.arch_extension` to confirm all three control surfaces are covered.
