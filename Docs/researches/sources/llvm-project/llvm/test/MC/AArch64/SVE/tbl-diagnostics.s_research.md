# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl-diagnostics.s`
Negative test for `tbl`, rejecting element-width mismatches and malformed table-list syntax, plus `movprfx` hazards. The visible semantics are simple: destination width must match table/index width, and the table operand uses a braced vector-list form even for a single register.
