# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCCodeEmitter.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCCodeEmitter.cpp`
Purpose: converts `MCInst` to big-endian machine-code bytes and emits fixups for symbolic operands. Important symbols: `getImmOpValue` computes bit offsets from generated `getOperandBitOffset`, `getPCRelEncoding` adds operand-field-relative fixups and optional TLS marker fixups, `getLenEncoding` encodes “length minus one”, and `encodeInstruction` serializes `getBinaryCodeForInstr` output bytewise. Dependencies/integration: depends on generated `SystemZGenMCCodeEmitter.inc`, `SystemZMCFixups.h`, `MCInstrInfo`, and MC-layer relocation handling. Risks/study notes: symbolic immediate handling assumes bit-offset data from TableGen stays in sync with `MCFixupKindInfos`; TLS markers are emitted as extra fixups at offset 0 and require backend/object-writer support.
