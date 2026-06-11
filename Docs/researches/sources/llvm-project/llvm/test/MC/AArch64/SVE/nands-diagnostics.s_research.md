# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/nands-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/nands-diagnostics.s`
Purpose: negative matcher coverage for flag-setting predicate `nands`. It mirrors `nand-diagnostics.s` by enforcing `.b` predicates and zeroing-only behavior. Integration role: keeps mnemonic-specific diagnostics stable for the flag-setting variant.
