# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax-diagnostics.s`
Negative operand validation for `ldfmax`/`ldbfmax` and their ordering variants, mirroring the structure of `ldfadd-diagnostics.s`. The repeated cases intentionally ensure every mnemonic suffix shares the same width and address restrictions. Integration role is broad semantic regression coverage for the max family; risk is drift between normal-FP and BF16 diagnostic paths.
