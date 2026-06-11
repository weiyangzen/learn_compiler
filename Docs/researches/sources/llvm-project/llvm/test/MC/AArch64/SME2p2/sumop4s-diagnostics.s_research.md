# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4s-diagnostics.s`
- Purpose: negative tests for `sumop4s`.
- Key coverage: invalid tile range, invalid low/high source bank placement, bad vector-list ranges, and invalid element suffix combinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: structurally identical to `sumop4a-diagnostics.s`; mainly guards mnemonic-specific matcher routing.
