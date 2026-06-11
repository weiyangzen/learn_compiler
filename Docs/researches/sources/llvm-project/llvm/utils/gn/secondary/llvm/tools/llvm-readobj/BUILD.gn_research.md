# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-readobj/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-readobj/BUILD.gn`
Purpose: builds `llvm-readobj` and `llvm-readelf`/optional `readelf` aliases. Key symbols: TableGen `Opts`, symlink loop/group, driver executable with many dumper sources for COFF/ELF/MachO/Wasm/XCOFF/Windows resources. Dependencies: BinaryFormat, CodeView, DWARF, MSF, PDB, Object, Option, Support, TargetParser. Integration: read-only structured object introspection tool. Risks/study: multi-format dumping architecture is explicit in source list.
