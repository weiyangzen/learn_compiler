# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.h

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCTargetDesc.h`
Purpose: public declarations for X86 MC target construction, utility helpers, enums, and generated register/instruction/subtarget interfaces.

Important symbols/configuration:
- Declares builder APIs for code emitter, asm backends, target streamers, ELF/Mach/COFF writers/streamers.
- `namespace X86_MC` utility declarations: memory-operand classification, address-size override test, `emitPrefix`, `createX86MCSubtargetInfo`.
- Defines `DWARFFlavour` and native register-number enum `N86`.
- Declares `getX86SubSuperRegister`.
- Includes generated enum tables for registers, instructions, subtarget features, mnemonic tables.

Dependencies:
- Standard LLVM MC forward declarations plus generated `.inc` files.

Integration role:
- Shared contract header spanning encoding, printing, streamer creation, and target registration.

Risks:
- Public utility surface is wide; consumers can become tightly coupled to MC-internal X86 details like `TSFlags` and memory operand numbering.

Study notes:
- Useful as a map of available X86 MC services before diving into implementations.
