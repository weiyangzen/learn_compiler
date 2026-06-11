# Research: sources/llvm-project/llvm/tools/llvm-readobj/CMakeLists.txt

Source group: `group-007213-fbd2d3319e68`
Grouped report: `Docs/researches/groups/group-007213-fbd2d3319e68_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/CMakeLists.txt`
- Build script for the `llvm-readobj` tool.
- Declares link-time component dependencies: `BinaryFormat`, DWARF/CodeView debug info, `Demangle`, `Object`, `Option`, `Support`, and `TargetParser`.
- Generates option-parser sources from `Opts.td` into `Opts.inc` via `tablegen`, with public target `ReadobjOptsTableGen`.
- Builds `llvm-readobj` from the listed source set, including `ARMWinEHPrinter.cpp`; `ARMEHABIPrinter.h` is header-only and therefore not listed as a compilation unit.
- Integration role: this is the build-time wiring that makes unwind printers part of the `llvm-readobj` executable and installs compatible symlinks (`llvm-readelf`, optionally `readelf`).
- Study note: `GENERATE_DRIVER` and `setup_host_tool` show this tool participates in LLVM’s standard driver/build infrastructure rather than being a standalone custom binary.
