# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ifunc.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ifunc.s`
- Purpose: test symbolization of GNU indirect function symbols.
- Important symbols/config: global `g_ifunc` and local `l_ifunc` are created with `.set` to resolver labels and `.type ... @gnu_indirect_function`.
- Dependencies/integration: exercises `.symtab` handling of `STT_GNU_IFUNC`.
- Risks/study notes: TODO notes missing filename recovery for the local ifunc from preceding `STT_FILE`.
