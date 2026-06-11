# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCCodeEmitter.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCCodeEmitter.cpp`
Purpose: core X86 machine-code encoder, translating `MCInst` plus operands/fixups into bytes.

Important symbols/configuration:
- `X86OpcodePrefixHelper` models REX/REX2/XOP/VEX/EVEX prefix fields and selects the minimal valid prefix kind.
- `X86MCCodeEmitter` methods:
  - `emitPrefixImpl`, `emitVEXOpcodePrefix`, `emitOpcodePrefix`, `emitREXPrefix`
  - `emitImmediate`, `emitRegModRMByte`, `emitSIBByte`, `emitMemModRMByte`
  - `encodeInstruction`
- Utility logic:
  - `isDispOrCDisp8` handles EVEX compressed disp8.
  - `getImmFixupKind`, `startsWithGlobalOffsetTable`, `hasSecRelSymbolRef`, `isPCRel32Branch`.
- Handles rich forms: RIP-relative, 16-bit addressing, SIB, prefix pseudo-flags, fixup specialization for GOT/TLS/SECREL/relaxations.

Dependencies:
- `X86BaseInfo`, `X86FixupKinds`, `X86MCAsmInfo`, `X86MCTargetDesc`, MC infrastructure, ELF relocation constants.

Integration role:
- Central ABI/binary-tooling implementation: every concrete instruction byte stream and relocation/fixup decision flows through here.

Risks:
- Extremely TSFlags-driven; correctness depends on TableGen metadata matching manual form logic.
- Many operand-order cases are encoded manually; subtle form drift can misencode without obvious compile-time failure.
- Fatal errors for illegal high-byte registers under REX/VEX/EVEX are runtime checks.
- Length check enforces 15-byte architectural limit only after full emission.

Study notes:
- The best reading order is: prefix helper, displacement/fixup helpers, `emitMemModRMByte`, then `encodeInstruction`.
- REX2/APX and EVEX handling are already intertwined with legacy paths; this file shows current extensibility pressure.
