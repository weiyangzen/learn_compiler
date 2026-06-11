# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/relativenames.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/relativenames.s`
Purpose: tests `--relativenames` path formatting against absolute and basename-only modes using minimal handcrafted DWARF5. Important config is `DW_AT_comp_dir = "/tmp"`, file name `foo/relativenames.s`, and a minimal `.debug_line` program mapping address 0 to line 4. Dependencies are DWARF5 CU and line-table parsing plus path-normalization logic. Integration role is validating filename post-processing, not symbol lookup depth; risk is brittleness in compact DWARF5 encodings.
