# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ftmopa-diagnostics.s`
- Purpose: negative tests for floating TMOP `ftmopa`.
- Key coverage: validates ZA range/type across multiple precision modes, 2-vector list structure, ZK lane-register bank, lane immediate range, and matching element widths between list/register operands.
- Dependencies: `+sme-tmop,+sme-f8f32,+sme-f8f16,+sme-f16f16`.
- Risks/study notes: this file exposes that `ftmopa` multiplexes several precision families under one mnemonic, so diagnostics are a major part of the contract.
