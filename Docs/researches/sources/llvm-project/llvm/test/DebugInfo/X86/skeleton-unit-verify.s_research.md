# Research: sources/llvm-project/llvm/test/DebugInfo/X86/skeleton-unit-verify.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/skeleton-unit-verify.s`
Purpose: verifier test for `DW_TAG_skeleton_unit` invariants. The abbrev table defines one skeleton unit with `DW_CHILDREN_no` and another with `DW_CHILDREN_yes`; two v5 skeleton CUs then exercise both cases, and verification should warn that one abbrev says children exist while the DIE has none, and error that skeleton compilation units must not have children. Dependencies are `llvm-dwarfdump --verify` unit/DIE validation paths. Study note: this is semantic verification, not just syntax parsing.
