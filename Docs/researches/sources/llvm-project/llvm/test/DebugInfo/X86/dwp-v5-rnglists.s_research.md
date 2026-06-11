# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-rnglists.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-rnglists.s`
Purpose: checks DWP handling of split-CU `DW_FORM_rnglistx` against `.debug_rnglists.dwo`, especially that the index-provided section offset rebases the chosen table correctly. Two rnglist tables exist, and the CU index points at the second one; within that table, index `1` should resolve to `LRLT1List1`. Dependencies are v5 package index routing and rnglists offset-table interpretation. Risk: without correct rebasing, lookup would target the dummy first table.
