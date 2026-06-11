# Research: sources/llvm-project/llvm/tools/dsymutil/dsymutil.h

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/dsymutil.h`
- Purpose: public declarations for debug-map parsing and symbol-table dumping.
- Important symbols: `ObjectFilterType`, `parseDebugMap`, `dumpStab`.
- Dependencies: `BinaryHolder`, `DebugMap`, `LinkOptions`, `StringSet`.
- Integration role: narrow header that lets the CLI drive either YAML/Mach-O debug-map parsing or STABS dumping without exposing the parser class.
- Risks: filter semantics are only documented here and enforced in implementation; only `N_OSO` entries are filtered per option help, which matters for callers expecting broader filtering.
- Study notes: `parseDebugMap` is the seam between CLI and Mach-O/YAML parsing modes.
