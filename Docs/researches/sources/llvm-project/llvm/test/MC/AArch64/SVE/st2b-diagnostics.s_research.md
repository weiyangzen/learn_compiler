# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2b-diagnostics.s`
Negative coverage for two-register byte stores `st2b`, validating immediate multiples-of-2 in `[-16,14]`, no-shift scalar offset rules, restricted predicates, exact two-register list shape, contiguous sequential registers, and `movprfx` incompatibility. The file’s main study value is showing how multi-vector store diagnostics add list-shape and stride rules on top of ordinary address/predicate validation.
