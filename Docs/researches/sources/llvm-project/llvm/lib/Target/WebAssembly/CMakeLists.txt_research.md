# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/CMakeLists.txt

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/CMakeLists.txt`
- Purpose: top-level build file for the WebAssembly backend.
- Important symbols/configuration: defines `WebAssembly` component group; runs extensive TableGen steps for asm matcher/writer, DAG isel, disassembler, fast isel, MC emitter, register bank/info, SD nodes, subtarget, and GlobalISel combiners; builds `WebAssemblyCodeGen` from a large source list; adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`, and `Utils` subdirectories.
- Dependencies/integration: this is the assembly point for the whole backend and its generated artifacts.
- Risks/study notes: useful as an index of major backend subsystems; generated includes used by the asm parser and type checker come from here.
