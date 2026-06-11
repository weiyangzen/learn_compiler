# Research: sources/llvm-project/llvm/test/MC/MachO/symbol-indirect.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/symbol-indirect.s`
Purpose: tests `.lazy_symbol_pointer`, `.non_lazy_symbol_pointer`, and `.indirect_symbol` together with local definitions, globals, and undefined externals. Symbols `sym_lsp_*` and `sym_nlp_*` verify section types, symbol kinds, and indirect-symbol table ordering. Study note: many commented-out FIXME blocks show still-missing compatibility diagnostics/support.
