# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCFixupKinds.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCFixupKinds.h`
- Purpose: defines the PowerPC target-specific fixup enum used throughout assembly encoding and relocation mapping.
- Important symbols: branch fixups (`fixup_ppc_br24`, `fixup_ppc_brcond14`, abs/notoc variants), half16/DS/DQ fixups, PCREL/IMM 32/34-bit fixups, and `fixup_ppc_nofixup`.
- Integration: shared contract across the assembler parser, MC code emitter/backend, and ELF/XCOFF object writers.
- Study notes: `fixup_ppc_nofixup` is intentionally “not a true fixup”; it is used to bind TLS-related semantic information without modifying instruction bits.
