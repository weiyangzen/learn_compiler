# Research: sources/llvm-project/llvm/test/MC/ELF/debug-hash-file.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-hash-file.s`
Tests `# 1 "/path/file"` handling for DWARF v4 and v5, both in compile-unit attributes and line tables, with and without `-fdebug-prefix-map`. It is a good reference for the version-dependent difference between split directory/name tables and v5’s full-path file entry.
