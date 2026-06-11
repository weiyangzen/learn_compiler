# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCFixups.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCFixups.h`
Purpose: defines SystemZ target fixup kinds and their bitfield metadata. Important symbols: PC-relative doubled-offset fixups, TLS-call marker, signed/unsigned immediate fixups from 1 to 48 bits, and `MCFixupKindInfos` describing bit offsets/widths. Dependencies/integration: consumed by both the MC code emitter and asm backend for encoding, range checks, and relocation creation. Risks/study notes: this table is ABI-critical; wrong offsets or widths corrupt instruction fields silently.
