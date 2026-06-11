# Research: sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.cpp`
- Purpose: parses `InstructionEncoding` records into a normalized encoding description for decoder generation and related binary tooling.
- Important symbols/configuration: `findOperandDecoderMethod` derives decoder functions from explicit `DecoderMethod`, register classes, or `RegClassByHwMode`; `parseFixedLenEncoding` and `parseVarLenEncoding` compute `KnownBits` plus `SoftFailMask`; `parseFixedLenOperands` and `parseVarLenOperands` derive operand bit fields, constant bits, tied-operand behavior, and decoder completeness.
- Dependencies: `InstructionEncoding.h`, `CodeGenInstruction`, `VarLenCodeEmitterGen`, `Record`, `BitsInit`, `DagInit`, `KnownBits`, and TableGen diagnostics.
- Integration role: converts declarative instruction encodings into structured data for decoder emission and validation. It is the main analysis layer between target encoding records and generated disassembler/decoder logic.
- Risks: fixed-length parsing enforces strong consistency between `Size`, `Inst`, and `SoftFail`, and fatally rejects extra nonzero/unknown upper bits. Operand discovery is name-based and sensitive to tied/suboperand naming. The `HasNoEncoding` fallback intentionally papers over certain empty fields and is marked as temporary behavior.
- Study notes: separate the problem into two passes: instruction-level known bits/soft-fail, then operand contribution mapping. The operand field reconstruction logic in `addOneOperandFields` is the most subtle part.
