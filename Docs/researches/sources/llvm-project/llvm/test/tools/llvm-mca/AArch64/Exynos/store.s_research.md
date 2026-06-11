# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/store.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/store.s`
Purpose: baseline integer store test for common scalar forms and pair stores. Important symbols are `stur`, `strb/strh/str`, register/extended-register offset stores, `stnp`, and `stp`; M3 uses extra uOps for extended-offset register forms while M4/M5 keep them single-uop. Dependencies/integration: validates generic integer store scheduler entries and addressing-mode lowering. Risks/study notes: a useful counterpart to `load.s`, especially for seeing which address-generation modes are modeled as separate work.
