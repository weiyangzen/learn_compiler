# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrFormats.td

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrFormats.td`
- Purpose: foundational TableGen instruction-format definitions shared by the SPIR-V target’s opcode descriptions.
- Important symbols/configuration:
  - `StringImm: Operand<i32>` with `PrintMethod = "printStringImm"`.
  - `class Op<...> : Instruction`: common base setting `Namespace = "SPIRV"`, `DecoderNamespace = "SPIRV"`, opcode field `Inst`, operand DAGs, asm string, patterns.
  - `UnknownOp`: pseudo opcode carrier for unrecognized instructions.
  - `Pseudo`: generic pseudo-instruction form with `isPseudo = 1`, `hasSideEffects = 0`.
- Dependencies: LLVM TableGen `Instruction` infrastructure.
- Integration role: all later `.td` opcode records build on these classes; this file defines the common encoding/printing schema for SPIR-V machine instructions.
- Risks:
  - `UnknownOp`/`Pseudo` being opcode `0` means downstream passes must treat them carefully and never emit them as real binary ops.
  - `StringImm` modeled as `i32` implies custom printer/consumer discipline for string payload handling.
- Study notes: read before `SPIRVInstrInfo.td`; it explains the structural conventions behind the very large opcode table.
