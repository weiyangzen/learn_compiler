# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcFixupKinds.h

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcFixupKinds.h`
- Purpose: declares SPARC-specific non-generic fixup kinds.
- Important symbols: `Sparc::fixup_sparc_call30`, `Sparc::fixup_sparc_13`, `LastTargetFixupKind`, `NumTargetFixupKinds`.
- Dependencies/integration: consumed by the MC code emitter, asm backend, and ELF object writer.
- Study notes: only two custom fixups are declared here; most other relocation-driven encodings are represented directly as ELF relocation kinds.
