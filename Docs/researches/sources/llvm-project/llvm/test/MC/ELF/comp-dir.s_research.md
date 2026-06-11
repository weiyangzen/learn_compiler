# Research: sources/llvm-project/llvm/test/MC/ELF/comp-dir.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/comp-dir.s`
Tests debug compilation directory selection via `-fdebug-compilation-dir` and via `PWD` symlink behavior when `-g` is enabled. It integrates command-line debug-path configuration with DWARF `DW_AT_comp_dir`.
