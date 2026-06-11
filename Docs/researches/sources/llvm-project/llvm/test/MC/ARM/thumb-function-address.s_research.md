# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-function-address.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-function-address.s`
Symbol-table test for Thumb-state bit propagation into function symbol values, including a `%gnu_indirect_function`. Important symbols are `func_label`, `foo_impl`, `foo_resolver`, `foo`, and `label`, with checks that bit 0 is set for Thumb functions but not for the later ARM-typed `label`. This protects function-address semantics and `.type` interaction with symbol state.
