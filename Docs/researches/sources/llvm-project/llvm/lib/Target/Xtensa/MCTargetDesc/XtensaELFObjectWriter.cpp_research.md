# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaELFObjectWriter.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaELFObjectWriter.cpp`
Implements Xtensa ELF relocation selection. The only explicit special case is `FK_Data_4` with `Xtensa::S_TPOFF`, which maps to `R_XTENSA_TLS_TPOFF`; otherwise `FK_Data_4` becomes `R_XTENSA_32` and all other fixups currently map to `R_XTENSA_SLOT0_OP`. It depends on Xtensa asm-info specifiers, ELF constants, and MC object-writer APIs. Risk/study note: relocation typing is intentionally coarse here, so any expansion of non-slot0 relocation use will require this file to grow.
