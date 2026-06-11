# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/ARM/aligned_line_tables.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/ARM/aligned_line_tables.s`
- Purpose/role: Regression for dumping `.debug_line` tables that begin at aligned offsets, and for rejecting intentionally unaligned padding.
- Key content: Generates two line tables in one section; assembly is parameterized by `ALIGN_4`, `ALIGN_8`, or `UNALIGNED_PADDING`. Checks use `llvm-nm` labels and dwarfdump output/warnings to distinguish aligned versus broken layouts.
- Risks/study notes: Good deep-dive fixture for raw DWARF line-table framing, offsets, and alignment sensitivity.
