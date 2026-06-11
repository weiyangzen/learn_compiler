# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dbg-asm.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dbg-asm.s`
Purpose: verifies debug section relocations generated from plain assembly debug info for COFF and ELF i386 targets. The only code body (`_a`) is incidental; the real checks are relocation entries from `.debug_info` to `.debug_abbrev`/`.debug_line` and from `.debug_aranges` to `.debug_info`, with target-specific relocation kinds (`IMAGE_REL_I386_SECREL` vs `R_386_32`). Dependencies are `llvm-mc`, object format lowering, and `llvm-readobj -r`. Risk: relocation spellings and section naming are format-sensitive, so this catches backend/linker-facing regressions early.
