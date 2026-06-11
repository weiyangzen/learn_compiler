# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues-diagnostics.s`
Negative diagnostic coverage for `ptrues`, mirroring `ptrue` but for the streaming predicate form; it validates rejection of invalid pattern spellings and out-of-range immediate patterns. Integration role is to pin parser behavior for the `ptrues` mnemonic specifically; study note: there is no `#all` case here, so coverage is narrower than `ptrue-diagnostics`.
