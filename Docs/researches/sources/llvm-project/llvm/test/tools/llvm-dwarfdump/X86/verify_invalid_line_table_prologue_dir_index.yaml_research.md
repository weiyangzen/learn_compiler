# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_table_prologue_dir_index.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_table_prologue_dir_index.yaml`
Purpose: tests prologue validation for a file entry whose `dir_idx` references a nonexistent include directory. The line table has exactly one include dir (`/tmp`) but the file entry uses `DirIdx: 2`; integration is pre-execution prologue validation, and the study note is that this is distinct from runtime `set_file` index validation.
