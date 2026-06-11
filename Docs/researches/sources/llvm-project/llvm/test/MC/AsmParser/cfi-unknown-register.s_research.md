# Research: sources/llvm-project/llvm/test/MC/AsmParser/cfi-unknown-register.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/cfi-unknown-register.s`
Shows `.cfi_rel_offset 99, 0` is accepted and printed even with an unknown register number. Integration role is documenting that numeric CFI register IDs are passed through rather than target-validated here.
