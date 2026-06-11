# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEFixupKinds.h

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/VEFixupKinds.h`
- Purpose: declares VE-specific fixup kinds used by assembler/emitter/object-writer code.
- Important symbols/config: `VE::Fixups` enum covers plain 32-bit refs, branch-relative, hi/lo, PC-relative hi/lo, GOT/GOTOFF/PLT, and TLS GD/TPOFF fixups.
- Dependencies/integration: referenced by asm info, code emitter, asm backend, and ELF object writer.
- Risks: enum ordering must stay consistent with fixup-info tables and relocation mappings.
- Study notes: concise index of VE relocation/fixup vocabulary.
