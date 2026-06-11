# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MachObjectWriter.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MachObjectWriter.cpp`
Purpose: Mach-O relocation writer for X86/X86-64, converting fixups/`MCValue` expressions into Mach relocation entries.

Important symbols/configuration:
- `X86MachObjectWriter` dispatches to `RecordX86Relocation` or `RecordX86_64Relocation`.
- Helpers:
  - `isFixupKindRIPRel`, `getFixupKindLog2Size`
  - `recordScatteredRelocation`
  - `recordTLVPRelocation`
- 64-bit path handles relocation kinds like `X86_64_RELOC_GOT`, `GOT_LOAD`, `TLV`, `BRANCH`, `SIGNED[_1/_2/_4]`, `SUBTRACTOR`.
- 32-bit path handles generic/scattered/TLVP relocations and section ordinals.

Dependencies:
- `X86FixupKinds`, `X86MCAsmInfo`, `X86MCTargetDesc`, Mach-O binary format and object-writer classes.

Integration role:
- Final object-file lowering stage for Mach-O after code emission has produced fixups.

Risks:
- Mach-O relocation rules are format-specific and full of corner cases; many unsupported combinations explicitly error.
- Scattered relocation encodes only 24-bit offsets; oversized sections can fail.
- 64-bit signed RIP-rel workaround logic depends on Darwin linker quirks.

Study notes:
- The comments are valuable: many branches exist solely to match Darwin assembler/linker behavior rather than abstract relocation theory.
- Compare this file with the emitter’s fixup kinds to understand the fixup-to-relocation handoff.
