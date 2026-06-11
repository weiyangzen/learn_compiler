# Research: sources/llvm-project/llvm/test/MC/X86/gotpcrelx.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/gotpcrelx.s`
Purpose: verify relaxable `@GOTPCREL` relocations become `GOTPCRELX` variants when enabled and remain plain `GOTPCREL` when `-x86-relax-relocations=false` or certain addends/sections block relaxation. Important symbols/config: expected `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, plus a `.norelax` section with offsetted forms that must stay unrelaxed. Integration role: this is a key assembler-to-linker contract test for relocation relaxation; risk/study note: comments document subtle exceptions worth studying.
