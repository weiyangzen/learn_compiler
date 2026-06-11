# Research: sources/llvm-project/llvm/tools/llvm-mc/llvm-mc.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc/llvm-mc.cpp`
- Purpose: driver for assembling, lexing, and disassembling machine code/assembly with extensive MC and DWARF options.
- Important symbols/config: many CLI flags covering input/output, disassembly style, debug-section compression, symbol definitions, target selection, MASM/Motorola lexing, DWARF generation, action modes, benchmarking, time tracing; helpers `GetTarget`, `GetOutputStream`, `fillCommandLineSymbols`, `AssembleInput`.
- Dependencies: almost every MC-layer object type, `Disassembler`, `DWARFCFIChecker`, compression support, target/host feature detection, time profiler.
- Integration role: centralizes CLI parsing and target setup, builds `MCContext`/`MCObjectFileInfo`/`MCStreamer` based on `-filetype` and action, then delegates to lexer, assembler parser, or text-byte disassembler.
- Risks: large driver with many cross-cutting options; some validations are late and mode-specific; environment-variable-driven DWARF metadata (`RC_DEBUG_OPTIONS`, `DEBUG_PRODUCER`) silently affects output; object output path has careful but subtle DWO/seekable-stream handling.
- Study notes: main branching points are `Action` and `FileType`; target feature handling includes `-mcpu=native`; `ValidateCFI` swaps in a special null streamer path instead of ordinary output.
