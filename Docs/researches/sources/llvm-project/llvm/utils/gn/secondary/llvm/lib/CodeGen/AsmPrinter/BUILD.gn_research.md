# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/AsmPrinter/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/CodeGen/AsmPrinter/BUILD.gn`
Purpose: builds `LLVMAsmPrinter`, the backend that lowers machine code state to assembly/object emission plus debug/unwind records. Key symbols: sources cover generic printer, DWARF/CodeView, exception handling for multiple targets, string/address pools, and pseudo probes. Dependencies: `Analysis`, `BinaryFormat`, `CodeGen`, multiple DebugInfo libs, `IR`, `MC`, `MCParser`, `Remarks`, `Support`, `Target`, `TargetParser`. Integration: central sink for many target codegen pipelines. Risks/study: this is a cross-cutting boundary between target-independent codegen and object/debug formats; changes here ripple widely.
