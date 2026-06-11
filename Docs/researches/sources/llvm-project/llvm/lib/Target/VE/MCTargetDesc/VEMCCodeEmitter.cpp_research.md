# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCCodeEmitter.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEMCCodeEmitter.cpp`
- Purpose: encodes VE `MCInst` into little-endian 64-bit instruction words and records necessary fixups.
- Important symbols/config: `VEMCCodeEmitter`, `encodeInstruction`, `getMachineOpValue`, `getBranchTargetOpValue`, `getCCOpValue`, `getRDOpValue`, and local `addFixup`.
- Dependencies/integration: uses generated `VEGenMCCodeEmitter.inc`, `MCSpecifierExpr`, VE fixup mapping, and `VECondCodeToVal`/`VERDToVal`.
- Risks: encoding/fixup placement is binary-tooling critical. Non-absolute non-specifier expressions currently hit `llvm_unreachable`, so supported expression forms are intentionally narrow.
- Study notes: read with disassembler and asm backend for full encode/decode/relocation flow.
