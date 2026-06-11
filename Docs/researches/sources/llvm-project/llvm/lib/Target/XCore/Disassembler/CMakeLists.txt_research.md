# Research: sources/llvm-project/llvm/lib/Target/XCore/Disassembler/CMakeLists.txt

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/Disassembler/CMakeLists.txt`
Builds the `LLVMXCoreDisassembler` component library from `XCoreDisassembler.cpp`.

Dependencies are intentionally minimal and MC-facing: `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`, `XCoreInfo`. Integration role is to register the XCore disassembler into the `XCore` target component without pulling in full codegen.

Risk/study note: the narrow link set highlights that decoding depends on generated tables and MC register info, not on the DAG/codegen pipeline.
