# Research: sources/llvm-project/llvm/tools/llvm-jitlink/CMakeLists.txt

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-jitlink/CMakeLists.txt`
Purpose: build configuration for `llvm-jitlink` and, conditionally, `llvm-jitlink-executor`. It links a large ORC/JITLink/object/disassembler set and adds platform-specific `network` or `socket` libs on Haiku/SunOS. Integration role: assembly point for the main tool and remote executor companion; study note is that `EXPORT_SYMBOLS` matters because runtime helper symbol resolution is part of the tool design.
