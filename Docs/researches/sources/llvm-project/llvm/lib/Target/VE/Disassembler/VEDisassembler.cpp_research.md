# Research: sources/llvm-project/llvm/lib/Target/VE/Disassembler/VEDisassembler.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/Disassembler/VEDisassembler.cpp`
- Purpose: decodes VE binary instructions into `MCInst` objects.
- Important symbols/config: `VEDisassembler`, register decoder tables for each register class, decode helpers (`DecodeASX`, `DecodeAS`, `DecodeMem*`, `DecodeCAS*`, `DecodeBranchCondition*`, `DecodeCCOperand`, `DecodeRDOperand`), `readInstruction64`, and generated `DecoderTableVE64`.
- Dependencies/integration: registers with `TargetRegistry::RegisterMCDisassembler`; relies on `VEMCTargetDesc`, VE condition/rounding helpers, and TableGen decoder tables.
- Risks: decoder correctness is ABI/tooling-critical. Endianness handling is explicit; register-class decoders reject odd-numbered F128/VM512 encodings, so malformed encodings fail hard.
- Study notes: symmetric counterpart to emitter/parser. The address mode decoders make VE’s memory operand layout visible.
