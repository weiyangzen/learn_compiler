# Research: sources/llvm-project/llvm/utils/TableGen/CodeEmitterGen.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CodeEmitterGen.cpp`
- Purpose: TableGen backend `gen-emitter` that generates machine-code encoding logic: `getBinaryCodeForInstr()` and optional `getOperandBitOffset()`.
- Important symbols: `CodeEmitterGen::run`, `getInstructionCases`, `addInstructionCasesForEncoding`, `addCodeToMergeInOperand`, `emitInstructionBaseValues`, `emitCaseMap`, `getVariableBit`. Core state is `BitWidth` and `UseAPInt`.
- Configuration/logic: Supports two encoding modes. Fixed-width encodings use `uint64_t`; wider encodings use `APInt`. It also supports per-hardware-mode `EncodingInfos`, selecting `InstBitsByHw` via `MCSubtargetInfo::HwMode_EncodingInfo`.
- Dependencies: Uses `CodeGenTarget`, `CodeGenInstruction`, `CodeGenHwModes`, `InfoByHwMode`, `VarLenCodeEmitterGen`, TableGen `BitsInit`/`VarBitInit`/`VarInit`, and runtime interfaces like `getMachineOpValue`, `reportUnsupportedInst`, `reportUnsupportedOperand`, and optional per-operand encoder methods / `PostEncoderMethod`.
- Integration role: This is the binary-tooling-critical path from declarative `Inst` bit patterns to target `MCCodeEmitter` implementations. It also emits operand-bit-offset metadata used by targets that need precise operand placement information.
- Risks: Missing operand names in `Inst` patterns cause generation errors. Bit merging assumes operand fragments can be reconstructed by scanning `BitsInit`; unusual nonconcrete layouts or naming mismatches will fail. Hardware-mode switching duplicates logic and depends on exact `EncodingInfos` completeness. `FirstSupportedOpcode` assumes the numbered instruction list is contiguous and ordered enough for table indexing.
- Study notes: The case-body uniquing (`CaseMapT`) is a code-size optimization: multiple opcodes or HwModes sharing identical emitted logic collapse into one `switch` body. Little-endian encoding support is handled early by `Target.reverseBitsForLittleEndianEncoding()`.
