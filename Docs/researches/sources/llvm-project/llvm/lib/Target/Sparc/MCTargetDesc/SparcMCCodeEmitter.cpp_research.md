# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCCodeEmitter.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCCodeEmitter.cpp`
- Purpose: encodes `MCInst` into 32-bit instruction words and emits relocation/fixup records for symbolic operands.
- Important symbols: `SparcMCCodeEmitter`, `encodeInstruction`, `getMachineOpValue`, `getCallTargetOpValue`, `getBranchTargetOpValue`, `getSImm5OpValue`, `getSImm13OpValue`, and the various branch-target encoders.
- Dependencies/integration: uses generated `SparcGenMCCodeEmitter.inc`, custom fixup kinds, ELF relocation codes, and the asm backend/object writer downstream.
- Risks: several operand paths assume only immediates or `MCSpecifierExpr`; unexpected symbolic expressions hit `llvm_unreachable`. TLS pseudo opcodes have hardcoded “phantom operand” indices whose only purpose is fixup emission, so instruction definitions and emitter code must stay synchronized.
- Study notes: this is where SPARC symbolic operands become concrete fixups such as `WDISP22`, `WDISP19`, `WDISP16`, `WDISP10`, `call30`, and immediate-field relocations.
