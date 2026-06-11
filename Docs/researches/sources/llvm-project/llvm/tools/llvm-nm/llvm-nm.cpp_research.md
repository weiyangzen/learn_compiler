# Research: sources/llvm-project/llvm/tools/llvm-nm/llvm-nm.cpp

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-nm/llvm-nm.cpp`
Implements the full `llvm-nm` driver and most format-specific symbol extraction/printing logic. Key symbols are `NMSymbol` (normalized per-symbol record), `NmOptTable`/`InfoTable` from `Opts.inc`, `getSymbolNMTypeChar(...)` overloads per object format, `getSymbolNamesFromObject`, `printSymbolList`, and Mach-O-heavy helpers such as `darwinPrintSymbol`, `dumpSymbolsFromDLInfoMachO`, and universal/archive dispatchers. Dependencies are wide: LLVM object readers for ELF/COFF/Mach-O/XCOFF/Wasm/IR/TAPI, `LLVMSymbolizer` for `--line-numbers`, and libOption for CLI parsing; this file is the integration hub that turns heterogeneous binary metadata into GNU/Darwin-compatible nm output. Risks/study notes: many global mutable flags drive control flow, Mach-O dyld synthesis is complex and easy to regress, some error paths intentionally continue while others abort a file/member, and output semantics depend subtly on option combinations like `--size-sort`, `--undefined-only`, `--format`, `--arch`, and `-s segname sectname`.
