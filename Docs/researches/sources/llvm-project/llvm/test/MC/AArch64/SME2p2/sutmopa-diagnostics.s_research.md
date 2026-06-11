# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sutmopa-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sutmopa-diagnostics.s`
- Purpose: negative tests for unsigned TMOP `sutmopa`.
- Key coverage: invalid ZA range, invalid 2-vector list alignment, invalid ZK bank, lane immediate overflow, and wrong ZA/source suffix combinations.
- Dependencies: `+sme-tmop`.
- Risks/study notes: compared with `stmopa-diagnostics.s`, this confirms signedness changes opcode behavior but not the broad operand-shape rules.
