# Research: sources/llvm-project/llvm/lib/Target/XCore/Disassembler/XCoreDisassembler.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/Disassembler/XCoreDisassembler.cpp`
Implements XCore instruction decoding for both 16-bit and 32-bit encodings. The class `XCoreDisassembler` overrides `getInstruction` and delegates most pattern matching to generated decoder tables, with many custom operand/register decode helpers.

Key helpers include `readInstruction16/32`, `DecodeGRRegsRegisterClass`, `DecodeRRegsRegisterClass`, `DecodeBitpOperand`, the compact register-field unpackers `Decode2OpInstruction` and `Decode3OpInstruction`, and many format-specific decoders (`Decode3RInstruction`, `DecodeL2RUSInstruction`, `DecodeL5RInstruction`, etc.). Fallback helpers like `Decode2OpInstructionFail` and `DecodeL2OpInstructionFail` reinterpret encodings as alternate long forms when the primary compact decode fails.

Dependencies are `MCDisassembler`, `MCDecoder`, `MCRegisterInfo`, generated `XCoreGenDisassemblerTables.inc`, and XCore enum headers. Integration role: this is the custom semantic glue around TableGen’s decoder tables, especially where compressed operand packing or ambiguous encodings need hand-written logic.

Risks/study notes: many helpers assume tight operand-value ranges and return `Fail` on out-of-range values; malformed bytes will be rejected rather than partially decoded. The fallback decode paths are important to study because they encode ISA overlap rules not obvious from the generated tables alone.
