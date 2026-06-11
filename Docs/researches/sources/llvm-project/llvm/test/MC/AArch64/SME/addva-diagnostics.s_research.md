# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addva-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-diagnostics.s`
Negative tests for `addva`, focused on legal ZA tile ranges and restricted predicate registers. Compared with `addha-diagnostics.s`, this omits the special matrix-shape diagnostics and concentrates on tile index and predicate class. Integration role is parser/validator coverage for vertical accumulate instructions.
