# Research: sources/llvm-project/llvm/test/MC/X86/no-elf-compact-unwind.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/no-elf-compact-unwind.s`
Purpose: verifies compact-unwind generation is Mach-O-only even when `.cfi_*` directives are present. Important symbols/config: function `__Z3barv`, `cfi_startproc/endproc`, and `MACHO` vs `ELF-NOT` checks. Integration role: object-format-specific unwind section policy; risk is accidentally emitting `__compact_unwind` for ELF.
