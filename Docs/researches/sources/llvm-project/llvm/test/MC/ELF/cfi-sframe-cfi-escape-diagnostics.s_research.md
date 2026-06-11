# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape-diagnostics.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape-diagnostics.s`
Under `--gsframe`, verifies that certain `.cfi_escape` forms are unrepresentable in SFrame and therefore produce warnings and no FDEs. Dependencies are x86-64 SFrame support and the translator from DWARF-ish CFI to SFrame model.
