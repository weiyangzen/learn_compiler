# Research: sources/llvm-project/llvm/tools/llvm-cgdata/CMakeLists.txt

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cgdata/CMakeLists.txt`
- Purpose: build recipe for the `llvm-cgdata` tool.
- Important symbols/configuration: links `CGData`, `CodeGen`, `Core`, `Object`, `Option`, `Support`; generates `Opts.inc` from `Opts.td` via tablegen target `CGDataOptsTableGen`; uses `GENERATE_DRIVER`.
- Dependencies: depends on LLVM tablegen infrastructure and `intrinsics_gen`.
- Integration role: wires option-definition generation into the tool build so `llvm-cgdata.cpp` can use the generated opt table.
- Risks and study notes: the tool relies on generated `Opts.inc`; any option ID/order changes originate in `Opts.td`, not the C++ parser.
