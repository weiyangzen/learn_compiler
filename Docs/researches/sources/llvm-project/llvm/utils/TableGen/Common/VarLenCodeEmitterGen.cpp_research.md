# Research: sources/llvm-project/llvm/utils/TableGen/Common/VarLenCodeEmitterGen.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/VarLenCodeEmitterGen.cpp`
Purpose: generates `MCCodeEmitter::getBinaryCodeForInstr` for targets whose instruction encodings are variable-length DAGs rather than fixed-width bitfields.

Important symbols/configuration:
- Internal generator class `VarLenCodeEmitterGen`
- `VarLenInst::buildRec` parses encoding DAG operators:
  - `ascend` / `descend` for concatenation order
  - `operand` for full operand insertion
  - `slice` for bit-range extraction
- `getCustomCoders` parses optional `(encoder "...")` / `(decoder "...")` directives.
- `run()` builds per-instruction/per-hwmode encodings, emits base-bit tables, then emits opcode switch cases.
- `emitInstructionBaseValues()` serializes fixed-bit fragments into `APInt`-backed tables.
- `getInstructionCaseForEncoding()` emits operand encoding calls into `Scratch`, inserts bits into `Inst`, and honors `PostEncoderMethod`.

Dependencies:
- TableGen model classes: `CodeGenTarget`, `CodeGenInstruction`, `CodeGenHwModes`, `EncodingInfoByHwMode`, `Record`
- LLVM containers/APIs: `DenseMap`, `ArrayRef`, `APInt`, `raw_ostream`
- Error reporting via `PrintFatalError`

Integration role:
- This is the variable-length alternative to classic `CodeEmitterGen`; it converts TableGen `Inst` DAG descriptions into emitted encoder code and static bit tables.

Risks:
- `CustomDecoder` is parsed into `EncodingSegment` but not used in this file; encoder generation is the active path here.
- Invalid or partially specified DAG fragments fail hard at TableGen time.
- Hardware-mode handling falls back to a universal encoding only if present; missing per-mode encodings become unreachable/error cases.

Study notes:
- Encoding is assembled least-significant-bit first via `Offset` bookkeeping.
- Generated code separates fixed bits (`Inst`) from operand-produced bits (`Scratch`), which makes the encoder easier to reason about than fixed-position masking code.
