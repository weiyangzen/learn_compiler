# Research: sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/CMakeLists.txt

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/CMakeLists.txt`
Purpose: build rule for the SystemZ disassembler component.

Important symbols/configuration: builds `LLVMSystemZDisassembler` from `SystemZDisassembler.cpp`, linking `MC`, `MCDisassembler`, `Support`, `SystemZDesc`, and `SystemZInfo`.

Dependencies/integration: pairs with MC target description and target info, not full codegen.

Risks: build-only metadata.

Study notes: confirms disassembler is an MC-layer library.
