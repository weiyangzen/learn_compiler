# Research: sources/llvm-project/llvm/test/MC/ELF/debug-hash-file-empty-dwarf.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-hash-file-empty-dwarf.s`
Verifies that even when no DWARF DIEs are emitted, the debug line table still records the preprocessor-style `# 1` main file, and that `-fdebug-prefix-map` rewrites it. The integration role is debug path tracking independent of full CU generation.
