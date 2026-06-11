# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4s-diagnostics.s`
- Purpose: negative tests for `smop4s`.
- Key coverage: same categories as `smop4a-diagnostics.s` but for the `s` mnemonic: invalid tile range, invalid low/high source banks, invalid vector lists, and type-suffix mismatches.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: this file exists partly to prove the matcher rules are shared across `a` and `s` variants, not accidentally specialized.
