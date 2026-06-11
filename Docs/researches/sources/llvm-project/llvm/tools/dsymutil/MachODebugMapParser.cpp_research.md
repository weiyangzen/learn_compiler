# Research: sources/llvm-project/llvm/tools/dsymutil/MachODebugMapParser.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/MachODebugMapParser.cpp`
- Purpose: parses Mach-O STABS debug maps from executables or YAML equivalents into `DebugMap` objects; also supports `--symtab` dumping.
- Important symbols: `MachODebugMapParser`, `parse`, `parseOneBinary`, `handleStabDebugMap`, `handleStabSymbolTableEntry`, `switchToNewDebugMapObject`, `switchToNewLibDebugMapObject`, `loadMainBinarySymbols`, `loadCurrentObjectFileSymbols`, `shouldIncludeObject`, exported `parseDebugMap` and `dumpStab`.
- Dependencies: `BinaryHolder`, `DebugMap`, `RelocationMap`, Mach-O object APIs, path handling, `WithColor`.
- Integration role: this is the front-end that turns a Mach-O binary’s STABS metadata into the `DebugMap` consumed by `DwarfLinkerForBinary`.
- Risks: duplicate OSO detection is only by `(path,timestamp)` and duplicates are skipped; library dSYM lookup depends on search paths and variant-suffix heuristics; missing objects or symbols usually warn and continue, which can produce incomplete debug maps; alias/ThinLTO suffix matching is heuristic.
- Study notes: the parser keeps per-current-object symbol maps and common-symbol tracking. `N_LIB` switches to external dSYM + relocation map mode; `N_OSO` opens raw object mode; `N_AST` records Swift module blobs separately.
