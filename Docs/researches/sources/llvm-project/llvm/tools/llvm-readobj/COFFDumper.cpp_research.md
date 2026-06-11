# Research: sources/llvm-project/llvm/tools/llvm-readobj/COFFDumper.cpp

Source group: `group-007214-3f01a1598020`
Grouped report: `Docs/researches/groups/group-007214-3f01a1598020_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/COFFDumper.cpp`

Purpose: implements the COFF/PE-specific `llvm-readobj` dumper by subclassing `ObjDumper`. It covers file/section headers, symbols, relocations, imports/exports, resources, TLS, load config, unwind info, CodeView debug info, LLVM-specific sections (`.llvm_stackmaps`, `.llvm_addrsig`, call-graph profile), and merged CodeView type dumping.

Important symbols/configuration:
- `COFFDumper`: central class holding `COFFObjectFile`, `ScopedPrinter`, relocation cache, CodeView string/checksum tables, compilation CPU type, and a `LazyRandomTypeCollection`.
- `LoadConfigTables`: scratch structure used to extract RVA/count pairs from the PE load-config directory and later print referenced tables.
- `COFFObjectDumpDelegate`: bridge from CodeView symbol dumping back into COFF-specific relocation/file-table helpers.
- Large enum tables (`ImageFileMachineType`, `ImageSectionCharacteristics`, `ImageDebugType`, `PELoadConfigGuardFlags`, etc.) define how raw COFF/PE constants are rendered.
- Behavior is gated by `opts::*` flags such as `CodeViewSubsectionBytes`, `SectionRelocations`, `SectionSymbols`, `SectionData`, and `ExpandRelocs`.

Dependencies:
- LLVM object model: `llvm::object::COFFObjectFile`, `SectionRef`, `RelocationRef`, import/export/resource iterators.
- LLVM debug formats: extensive CodeView support (`CVSymbolDumper`, `TypeDumpVisitor`, subsection refs), Win64/ARM Windows EH printers, stack map printer.
- PE/COFF binary layouts from `llvm/BinaryFormat/COFF.h` and runtime helpers like `BinaryStreamReader`, `LEB128`, `ScopedPrinter`.

Integration role:
- `createCOFFDumper()` is the entry point used by `llvm-readobj` to select this backend for COFF inputs.
- The file translates raw COFF/PE structures into the tool’s structured printer output, and also contributes `dumpCodeViewMergedTypes()` for merged type-stream presentation.
- It sits at the boundary between low-level object parsing and user-facing diagnostics/output formatting.

Risks:
- Many paths are fail-fast via `reportError`; malformed binaries can terminate dumping instead of partially recovering.
- Several routines rely on precise offsets/relocations (`resolveSymbolName`, CodeView subsection walking, pseudo-reloc parsing); off-by-one or corrupt metadata is treated as parse failure.
- `printRVATable` computes `TableVA + Count * EntrySize - 1`; zero-count callers would underflow if not filtered earlier.
- Pseudo-relocation and resource parsing contain manual pointer reinterpretation and version/signature checks, so ABI/layout drift is a maintenance hotspot.

Study notes:
- Read `printCodeViewSymbolSection()` and `initializeFileAndStringTables()` first to understand subsection framing, deferred line-table handling, and how relocation-backed names are recovered.
- `printCOFFLoadConfig()` shows LLVM’s pattern for versioned PE structure decoding: print only fields proven present by `Size`, while caching referenced tables for later traversal.
- `printSymbol()` is the best map of COFF auxiliary symbol variants and how section/COMDAT metadata is surfaced.
