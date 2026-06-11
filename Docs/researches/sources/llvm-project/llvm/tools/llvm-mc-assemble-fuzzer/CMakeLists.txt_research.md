# Research: sources/llvm-project/llvm/tools/llvm-mc-assemble-fuzzer/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc-assemble-fuzzer/CMakeLists.txt`
- Purpose: build recipe for the assembler-side MC fuzzer.
- Important symbols/config: links all asm parsers/descs/infos plus `MC`, `MCParser`, `Support`, `TargetParser`; uses `add_llvm_fuzzer`.
- Dependencies: libFuzzer-style integration via LLVM’s CMake helpers.
- Integration role: produces the target-configurable assembler fuzz target.
- Risks: target coverage depends entirely on linked target components.
- Study notes: unlike `llvm-mc`, this target omits disassembler/object-analysis components and stays narrowly assembler-focused.
