# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa-diagnostics.s`
- Purpose: negative tests for signed TMOP accumulate `stmopa`.
- Key coverage: invalid ZA range, misaligned 2-vector lists, invalid ZK lane register bank, lane-immediate overflow, and invalid destination/type suffix combinations.
- Dependencies: `+sme-tmop`.
- Risks/study notes: the file shows `stmopa` accepts byte and halfword source flavors but only `za?.s` destinations.
