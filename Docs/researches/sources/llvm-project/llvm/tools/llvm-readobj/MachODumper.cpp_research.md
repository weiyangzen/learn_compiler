# Research: sources/llvm-project/llvm/tools/llvm-readobj/MachODumper.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/MachODumper.cpp`
- Purpose: Mach-O-specific `ObjDumper` implementation for `llvm-readobj`; prints Mach headers, sections, relocations, symbols, stack maps, CG profiles, needed libraries, and selected load-command views.
- Key symbols/config: `MachODumper`; large `EnumEntry` tables for header/CPU/section/symbol decoding; POD helpers `MachOSection`, `MachOSegment`, `MachOSymbol`; 32/64-bit adapters `getSection`, `getSegment`, `getSymbol`; output gated by global `opts::*` flags and Mach-O-specific options.
- Integration, risks, study notes: depends on `MachOObjectFile`, `ScopedPrinter`, `BinaryStreamReader`, and `StackMapParser`; created by `createMachODumper`. `printDynamicSymbols()` is empty, `printUnwindInfo()` is explicitly unimplemented, `getMask()` has a TODO and trusts protection bits, and several load-command printers trust on-disk sizes/indices directly.
