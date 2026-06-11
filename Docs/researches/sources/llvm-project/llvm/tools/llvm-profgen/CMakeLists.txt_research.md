# Research: sources/llvm-project/llvm/tools/llvm-profgen/CMakeLists.txt

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/CMakeLists.txt`
Purpose: build definition for the `llvm-profgen` tool.

Important symbols/configuration:
- `LLVM_LINK_COMPONENTS` pulls in target descriptors/disassemblers, DWARF/PDB debug info, MC/Object/Core/IPO/ProfileData/Support/Symbolize/TargetParser.
- `add_llvm_tool(llvm-profgen ...)` compiles `llvm-profgen.cpp`, `PerfReader.cpp`, `CSPreInliner.cpp`, `ProfiledBinary.cpp`, `ProfileGenerator.cpp`, `MissingFrameInferrer.cpp`.

Dependencies:
- Build explicitly depends on IPO and ProfileData, which matches use of sample-profile and profiled-call-graph logic.
- Symbolization and binary decoding dependencies indicate this tool works directly from binaries and debug info.

Integration role:
- Declares the profgen executable’s implementation boundary and the LLVM libraries required to link perf-trace decoding, symbolization, and profile generation.

Risks:
- `AllTargets*` linkage is broad and may increase link time/binary size, but supports cross-target disassembly/symbolization needs.

Study notes:
- This file is the quickest map of the tool’s major source files and its dependence on binary/debug/profile infrastructure.
