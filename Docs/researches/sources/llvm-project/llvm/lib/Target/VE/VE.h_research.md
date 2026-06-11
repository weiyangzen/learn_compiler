# Research: sources/llvm-project/llvm/lib/Target/VE/VE.h

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VE.h`
Purpose: top-level VE backend interface plus shared inline helpers for condition codes, rounding modes, special immediates, and vector-width constants.

Important symbols/configuration:
- Pass/entry declarations: `createVEISelDag`, `createLVLGenPass`, `initializeVEAsmPrinterPass`, `initializeVEDAGToDAGISelLegacyPass`, `LowerVEMachineInstrToMCInst`.
- Condition code enum `VECC::CondCode` and rounding enum `VERD::RoundingMode` must stay synchronized with `.td` definitions.
- Conversion helpers: `VECondCodeToString`, `stringToVEICondCode`, `stringToVEFCondCode`, `VECondCodeToVal`, `VEValToCondCode`, `VERDToString`, `stringToVERD`, `VERDToVal`, `VEValToRD`.
- Immediate helpers encode/decode VE “MImm” bitstream immediates: `isMImmVal`, `val2MImm`, `mimm2Val`, `M0`, `M1`.
- Architectural constants: `StandardVectorWidth = 256`, `PackedVectorWidth = 512`.

Dependencies/integration:
- Used by lowering, selection, frame lowering, and asm emission for shared ABI/encoding rules.
- Pulls in `VEMCTargetDesc.h`, `TargetMachine.h`, `StringSwitch`, and `ErrorHandling`.

Risks/study notes:
- Many helpers `llvm_unreachable` on invalid values; callers must validate earlier.
- Integer/floating condition codes intentionally reuse textual mnemonics but map to different enum spaces and value encodings.
- `MImm` support is tightly tied to VE instruction encoding semantics; mistakes here affect instruction selection and immediate materialization broadly.
