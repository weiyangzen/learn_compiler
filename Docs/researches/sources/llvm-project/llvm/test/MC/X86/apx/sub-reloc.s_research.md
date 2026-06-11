# Research: sources/llvm-project/llvm/test/MC/X86/apx/sub-reloc.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-reloc.s`
- Purpose: relocation test for APX `sub` with symbolic immediates, including `{nf}` forms.
- Important symbols/config: checks all immediate relocation widths and sign behavior, across destructive and non-destructive forms, reg and memory destinations.
- Dependencies/integration: object emission path via `llvm-mc -filetype=obj` and `llvm-readobj -r`.
- Risks: `{nf}` should not affect relocation typing; this file ensures relocation logic is operand-size-driven rather than modifier-driven.
- Study notes: useful contrast with `sbb-reloc.s` because it extends the same relocation idea to `{nf}` and richer APX forms.
