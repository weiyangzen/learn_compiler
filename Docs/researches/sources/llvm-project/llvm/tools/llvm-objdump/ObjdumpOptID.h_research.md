# Research: sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOptID.h

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOptID.h`
- Purpose: defines the `ObjdumpOptID` enum used by LLVM’s generated option table machinery.
- Important symbols: `enum ObjdumpOptID`, `OBJDUMP_INVALID`, and macro expansion from `ObjdumpOpts.inc`.
- Dependencies: `llvm/Option/OptTable.h` and the generated `.inc` file derived from `ObjdumpOpts.td`.
- Integration role: `llvm-objdump.cpp` uses these IDs for parsing (`InputArgs.hasArg(...)`, `getLastArg(...)`) and for generated table construction.
- Risks: this header is mechanically tied to `ObjdumpOpts.inc`; enum stability depends on TableGen output order.
- Study notes: the real source of truth for flags is `ObjdumpOpts.td`; this header is the typed bridge into C++.
