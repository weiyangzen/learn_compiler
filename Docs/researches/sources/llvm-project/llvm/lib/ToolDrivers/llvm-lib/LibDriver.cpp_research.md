# Research: sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/LibDriver.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/LibDriver.cpp`
- Purpose: `lib.exe`-compatible archive/import-library driver with support for COFF objects, bitcode, resources, import libraries, and nested archives.
- Important symbols: `LibOptTable`, `getDefaultOutputPath`, `getSearchPaths`, `findInputFile`, `doList`, `getCOFFFileMachine`, `getBitcodeFileMachine`, `machineMatches`, `appendFile`, `llvm::libDriverMain`.
- Dependencies: archive writer, COFF parser, bitcode triple reader, Windows machine helpers, `.def` parser, generated `Options.inc`, environment variable `LIB`.
- Integration role: handles two major modes: `/def` import-library generation via `writeImportLibrary()`, and general `.lib` creation via `writeArchive()`. Also implements MSVC-compatible behaviors such as response-file expansion, reverse listing order, archive flattening, and path-based deduplication.
- Risks: many fatal paths call `exit(1)` from helpers, so the driver is not library-friendly internally; machine inference is strict and ARM64EC has special rejection/compat rules; adding an archive recursively extracts members rather than nesting, which is compatibility-driven but non-obvious; thin archive path rewriting only adjusts relative names.
- Study notes: `appendFile()` is the core normalization step. It validates file kind, recursively expands archives, and enforces library-machine consistency before `writeArchive()` ever runs.
