# Research: sources/llvm-project/llvm/tools/llvm-readobj/XCOFFDumper.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/XCOFFDumper.cpp`
- Purpose: XCOFF-specific dumper covering file headers, auxiliary headers, sections, relocations, symbols, loader section data, exception section, string table, and import-file reporting.
- Key symbols/config: `XCOFFDumper`; many `EnumEntry` tables for storage classes, relocation types, aux-entry kinds, section flags, and CPU/lang IDs; heavy templating shares 32/64-bit logic and multiple aux-entry layouts.
- Integration, risks, study notes: depends on `XCOFFObjectFile`, demangling, and `ScopedPrinter`. Several features are still unimplemented or hard-fail (`printDynamicSymbols`, `printUnwindInfo`, `printStackMap`, and section-local reloc/symbol/data dumping via `report_fatal_error`), and much of the loader/aux parsing relies on pointer reinterpretation with only selective bounds checking.
