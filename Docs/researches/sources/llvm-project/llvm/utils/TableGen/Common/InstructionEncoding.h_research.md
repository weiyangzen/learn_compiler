# Research: sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.h`
- Purpose: declares the structured representation of a parsed instruction encoding.
- Important symbols/configuration: `EncodingField` describes a span mapping from instruction bits to operand bits; `OperandInfo` stores name, decoder, constant bits, completeness, and per-field mappings; `InstructionEncoding` exposes encoding metadata (`InstBits`, `SoftFailMask`, decoder method, operand info) and the parsing helpers used by the constructor.
- Dependencies: LLVM ADTs, `KnownBits`, APInt via `KnownBits`, and forward declarations for TableGen/codegen structures.
- Integration role: downstream code can reason about opcode masks, mandatory bits, operand extraction, and whether custom or generated decoders are required, without reinterpreting raw TableGen records.
- Risks: `OperandInfo::Name` is a `StringRef`, so lifetime depends on underlying record data stability. `getMandatoryBits()` assumes `SoftFailMask` semantics are “may vary” rather than “must fail,” which callers need to interpret correctly.
- Study notes: this header is compact; pair it with the `.cpp` constructor to see how each field is derived.
