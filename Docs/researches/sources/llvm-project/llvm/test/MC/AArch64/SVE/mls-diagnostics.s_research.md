# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mls-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mls-diagnostics.s`
Purpose: negative tests for `mls`, mirroring `mla-diagnostics.s`. It keeps the restricted-predicate and width-matching error contracts stable. Study note: this file exists to ensure mnemonic-specific matcher tables do not accidentally share wrong diagnostics.
