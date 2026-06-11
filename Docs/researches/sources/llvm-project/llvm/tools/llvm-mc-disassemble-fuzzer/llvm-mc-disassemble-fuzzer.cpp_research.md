# Research: sources/llvm-project/llvm/tools/llvm-mc-disassemble-fuzzer/llvm-mc-disassemble-fuzzer.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc-disassemble-fuzzer/llvm-mc-disassemble-fuzzer.cpp`
- Purpose: fuzz harness for target disassembly through the C API.
- Important symbols/config: same target/subtarget CLI pattern as assembler fuzzer; `DisassembleOneInput`; `LLVMCreateDisasmCPUFeatures`; `InsnLimit`; `LLVMFuzzerInitialize`.
- Dependencies: LLVM C disassembler/target APIs, command-line parsing, host feature string building.
- Integration role: creates a fresh disassembler context per input, repeatedly calls `LLVMDisasmInstruction` over a mutable byte buffer, then disposes the context.
- Risks: `InsnLimit` logic appears inverted: it breaks when `InstructionsProcessed < InsnLimit`, so it exits too early instead of stopping after the limit; `Consumed == 0` ends the loop but malformed decoder behavior still depends on target implementation.
- Study notes: unlike assembler fuzzer, this path does not build MC C++ objects manually; it is a thin harness around the public C API.
