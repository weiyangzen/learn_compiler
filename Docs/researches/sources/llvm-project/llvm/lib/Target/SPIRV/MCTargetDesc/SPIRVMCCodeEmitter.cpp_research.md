# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCCodeEmitter.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCCodeEmitter.cpp`
- Purpose: encodes SPIR-V `MCInst` into binary word streams.
- Key symbols: `SPIRVMCCodeEmitter`, `encodeInstruction`, `encodeUnknownType`, helpers `hasType`, `emitOperand`, `emitTypedInstrOperands`, `emitUntypedInstrOperands`, generated `getBinaryCodeForInstr`.
- Dependencies/integration: relies on generated opcode encodings and `SPIRV::getIDFromRegister`; encodes the SPIR-V first word as `<word-count><opcode>`.
- Risks/study notes: special-cases result-type/result-id ordering because MCInst operand order differs from binary SPIR-V operand order for typed defs; unknown opcodes use custom `UNKNOWN_type` layout.
