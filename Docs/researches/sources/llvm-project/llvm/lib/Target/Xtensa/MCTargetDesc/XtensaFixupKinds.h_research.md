# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaFixupKinds.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaFixupKinds.h`
Defines the target-specific fixup-kind enum used by the assembler/backend. Important entries cover 6/8/12-bit branches, 18-bit jump/call, 16-bit `L32R`, and 8-bit loop fixups, bounded by `FirstTargetFixupKind`/`LastTargetFixupKind`. It integrates directly with the MC code emitter, asm backend, and disassembler’s relocation semantics. Study note: this file is the canonical list of reloc/fixup forms the current MC layer understands.
