# Research: sources/llvm-project/llvm/lib/Target/XCore/CMakeLists.txt

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/CMakeLists.txt`
Top-level build recipe for the XCore backend. It declares the `XCore` component group, runs TableGen for asm writer, calling convention, DAG isel, disassembler, instruction/register/subtarget metadata, then builds the `XCoreCodeGen` target and subdirectories.

Important configuration is `LLVM_TARGET_DEFINITIONS XCore.td`, the list of generated `.inc` outputs, and the link set for `XCoreCodeGen` (`Analysis`, `CodeGen`, `SelectionDAG`, `XCoreDesc`, `XCoreInfo`, etc.). It also exposes `XCoreCommonTableGen` as a public tablegen target.

Integration role: this file is the assembly point for the backend’s codegen, MC, disassembler, and target-info pieces. Risk/study note: the link/component lists document architectural layering; missing generated dependencies here would break a large fraction of the backend.
