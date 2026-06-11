# Research: sources/llvm-project/llvm/tools/llvm-objdump/COFFDump.cpp

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/COFFDump.cpp`
COFF-specific objdump implementation covering PE headers, imports/exports, TLS/load-config data, symbol tables, and Win64 unwind metadata. Important symbols are `COFFDumper`, `printPEHeader`, `printCOFFUnwindInfo`, `printRuntimeFunction[Rels]`, `getPDataSection`, and helpers for resolving relocations/symbol names in object-file `.pdata` unwind records. Dependencies include `llvm/Object/COFF.h`, `COFFImportFile`, `Win64EH`, demangling, and the shared `llvm-objdump.h` dumper/reporting infrastructure; this file is the COFF backend behind objdump’s “private headers” and unwind/symbol-table views. Risks/study notes: heavy pointer reinterpretation of on-disk layouts, only AMD64 unwind decoding is supported, many parsing helpers early-return on malformed data, and object vs executable unwind handling differs substantially because relocations substitute for linked RVAs in `.obj` files.
