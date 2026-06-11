# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-diags.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-diags.s`
Purpose: negative coverage for relocation modifiers unsupported on COFF. Important specifiers are `:got:`, `:tlsdesc:`, `:gottprel:`, `:dtprel_*:`, `:abs_g0:` plus an unsupported label difference in `.short`; integration is target-format-specific relocation parsing, with risk of ELF relocation syntax leaking into COFF.
