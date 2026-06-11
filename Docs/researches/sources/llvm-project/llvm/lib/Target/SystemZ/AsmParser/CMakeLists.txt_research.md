# Research: sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/CMakeLists.txt

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/CMakeLists.txt`
Purpose: build rule for the SystemZ assembly parser component.

Important symbols/configuration: builds `LLVMSystemZAsmParser` from `SystemZAsmParser.cpp`, linking `MC`, `MCParser`, `Support`, `SystemZDesc`, and `SystemZInfo`, and adds it to the `SystemZ` component.

Dependencies/integration: parser sits on top of MC target description and target info.

Risks: build-only metadata.

Study notes: useful for understanding parser layering: it depends on descriptors, not full codegen.
