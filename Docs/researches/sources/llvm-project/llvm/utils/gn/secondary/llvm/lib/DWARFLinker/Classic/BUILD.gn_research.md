# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DWARFLinker/Classic/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/DWARFLinker/Classic/BUILD.gn`
Purpose: builds classic DWARF linker implementation `LLVMDWARFLinker`. Key symbols: linker, compile-unit handling, decl contexts, and streamer. Dependencies: base DWARF linker, AsmPrinter, low-level DWARF, MC, Object, Support, TargetParser. Integration: used by `dsymutil`/`llvm-dwarfutil` style flows. Risks/study: parallel and classic variants coexist; consumers must pick intentionally.
