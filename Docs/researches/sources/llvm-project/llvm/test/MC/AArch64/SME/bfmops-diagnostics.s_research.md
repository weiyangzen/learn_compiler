# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops-diagnostics.s`
Negative counterpart for `bfmops`, with the same tile, predicate, qualifier, and width constraints as `bfmopa-diagnostics.s`. Its role is to ensure the second BF16 matrix-op mnemonic shares the same validation rules. Risk is duplicated validation code getting out of sync between the two mnemonics.
