# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file.s`
- Purpose: symtab-only filename attribution for local symbols using preceding `STT_FILE`.
- Important symbols/config: three `.file` directives before `local1`, `local2`, `local3`; symbolizer queries `0`, `1`, `2` should map each symbol to `1.c`, `2.c`, `3.c`.
- Dependencies/integration: validates local-symbol filename tracking without needing DWARF line info.
- Risks/study notes: demonstrates filename association is positional in the symtab stream.
