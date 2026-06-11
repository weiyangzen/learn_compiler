# Research: sources/llvm-project/llvm/tools/llvm-mc-disassemble-fuzzer/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc-disassemble-fuzzer/CMakeLists.txt`
- Purpose: build recipe for the disassembler-side MC fuzzer.
- Important symbols/config: links all target descs/disassemblers/infos plus `MC`, `MCParser`, `Support`, `TargetParser`; uses `add_llvm_fuzzer`.
- Dependencies: LLVM C disassembler API and target disassembler libs.
- Integration role: produces the fuzz target that decodes raw bytes into assembly strings.
- Risks: narrower link surface than assembler fuzzer; only disassembler paths are exercised.
- Study notes: target initialization differs from assembler variant by using `AllTargetsDisassemblers`.
