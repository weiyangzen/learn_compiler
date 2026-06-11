# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-diagnostics.s`
- Purpose: negative tests for `smop4a`.
- Key coverage: rejects bad ZA tile ranges, invalid first/second source bank placement, bad vector-list bank/range, and wrong element suffix combinations for `.s` and `.d` destinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: small but high-signal summary of the operand matcher rules for the signed MOP4A family.
