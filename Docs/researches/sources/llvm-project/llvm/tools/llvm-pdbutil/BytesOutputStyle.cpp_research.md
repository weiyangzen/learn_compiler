# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/BytesOutputStyle.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/BytesOutputStyle.cpp`
- Implements a byte-oriented dump mode for `llvm-pdbutil`, focused on raw MSF/PDB stream regions and selected DBI/TPI/module substreams.
- Important symbols: `StreamSpec`, `parseStreamSpec`, `parseStreamSpecs`, `BytesOutputStyle::dump`, `initializeTypes`, and dump helpers for blocks, bytes, stream data, name map, module symbol/line chunks, and type-index extraction.
- Dependencies: PDB native streams (`InfoStream`, `DbiStream`, `ModuleDebugStreamRef`, `TpiStream`), MSF layouts, `LazyRandomTypeCollection`, and `LinePrinter` formatting helpers.
- Integration role: low-level inspection path complementary to semantic dump modes. It is driven by global `opts::bytes::*` settings and shares utilities like `discoverStreamPurposes`.
- Risks / study notes: range validation is strict and returns errors for out-of-bounds block/byte ranges. `dumpModuleC13` can either show whole C13 regions or split individual subsections, which is useful when studying subsection framing.
