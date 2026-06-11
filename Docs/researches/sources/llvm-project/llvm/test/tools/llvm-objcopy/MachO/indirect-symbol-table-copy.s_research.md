# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/indirect-symbol-table-copy.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/indirect-symbol-table-copy.s`
- Purpose: Regression test that `llvm-objcopy` copies Mach-O indirect symbol tables correctly. It builds `__nl_symbol_ptr` and `__la_symbol_ptr` sections, marks indirection with `.indirect_symbol`, then checks both symbol records and indirect symbol entries.
- Dependencies/integration/risk/study notes: Important symbols are `bar`, `baz`, `foo`; important directives are `.non_lazy_symbol_pointer`, `.lazy_symbol_pointer`, and `.indirect_symbol`. Study the checked `0x80000000` sentinel and symbol index mapping, since indirect-table corruption is easy when symbol order changes.
