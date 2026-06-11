# Research: sources/llvm-project/llvm/test/MC/COFF/dwarf64-err.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/dwarf64-err.s`
Purpose: negative test that `-dwarf64` is rejected for `x86_64-unknown-windows-gnu`. Dependency is only `llvm-mc` diagnostics; integration role is guarding unsupported DWARF format on this target, and the study note is that the failure is target-policy, not syntax-related.
