# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchFixupKinds.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchFixupKinds.h`
- Purpose: defines LoongArch target fixup enum values and their ordering contract.
- Important symbols/configuration: `fixup_loongarch_b16/b21/b26`, `abs_hi20`, `abs_lo12`, `abs64_lo20`, `abs64_hi12`, sentinel `fixup_loongarch_invalid`.
- Dependencies: `MCFixup::FirstTargetFixupKind`.
- Integration role: shared numbering between code emitter, asm backend, and ELF writer.
- Risks: header comment says order must exactly match `MCFixupKindInfo` in `LoongArchAsmBackend.cpp`; reordering breaks encoding/relocation behavior.
