# Research: sources/llvm-project/llvm/tools/llvm-exegesis/CMakeLists.txt

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/CMakeLists.txt`
- Purpose: builds the `llvm-exegesis` tool and links per-target exegesis backends.
- Important configuration: adds `lib/` first to define `LLVM_EXEGESIS_TARGETS`; appends each enabled target’s asm parser/codegen/desc/disassembler/info components; builds `llvm-exegesis.cpp`; links `LLVMExegesis` plus `LLVMExegesis${target}` static libs.
- Dependencies/integration: target list is data-driven from the subdirectory; tool is built with dylib linking disabled.
- Risks/study notes: supported targets are compile-time dependent; link surface grows with enabled targets.
