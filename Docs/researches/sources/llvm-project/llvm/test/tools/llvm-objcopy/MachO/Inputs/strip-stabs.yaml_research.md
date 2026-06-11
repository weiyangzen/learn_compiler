# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-stabs.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-stabs.yaml`
- Purpose: Mach-O executable fixture specifically including STABS/debug-style symbol entries in the symbol table. It targets strip behavior around legacy debug symbols without involving DWARF sections.
- Dependencies/integration/risk/study notes: The dense `NameList` includes `n_type` values such as `0x64`, `0x66`, `0x24`, alongside normal externals. Study note: this file separates “symbol table cleanup” bugs from “debug section rewrite” bugs.
