# Research: sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.cpp

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/ARMWinEHPrinter.cpp`
- Implements Windows-on-ARM and ARM64 unwind-info decoding for `llvm-readobj`.
- The file has two main roles: pretty-printing `ARM::WinEH::ReturnType`, and implementing `ARM::WinEH::Decoder`, which understands `.pdata` runtime-function records and `.xdata` unwind bytecode.
- Decoder design is table-driven for both 32-bit ARM (`Ring`) and ARM64 (`Ring64`). Each opcode routine prints the unwind operation as a synthesized assembly-like effect and advances the decode cursor.
- Symbol/section resolution is substantial infrastructure here: `getSectionContaining`, `getSymbol`, relocation-based `getRelocatedSymbol`, `getPreferredSymbol`, and `getSymbolForLocation` bridge raw RVAs/offsets to human-readable names.
- `dumpXDataRecord()` parses exception-data headers, epilogue scopes, handler metadata, and unwind bytecode. `dumpPackedEntry`, `dumpPackedARM64Entry`, and `dumpUnpackedEntry` cover the different runtime-function encodings.
- Integration role: architecture-specific inspection backend for `llvm-readobj` COFF unwind metadata, directly reflecting Windows ARM/ARM64 ABI encodings.
- Risks: many code paths treat malformed metadata as fatal usage errors. The decoder prints semantics rather than executing validation, so “reserved”/“invalid” outputs are best-effort diagnostics. Several routines rely on exact bitfield conventions from `llvm/Support/ARMWinEH.h`; the visible code is tightly coupled to that ABI layout.
