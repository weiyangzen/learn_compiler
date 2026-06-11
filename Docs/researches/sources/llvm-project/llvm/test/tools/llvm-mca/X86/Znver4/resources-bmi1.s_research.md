# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-bmi1.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-bmi1.s`
Purpose: Znver4 scheduler regression for BMI1 scalar bit-manipulation ops: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across 16/32/64-bit and memory/register forms. Important configuration is broad operand-width coverage and normalization to explicit mnemonic suffixes in `CHECK` (`andnl`, `tzcntq`, etc.). The model distinguishes single-uOp vs two-uOp memory forms: e.g. `andn` stays 1 uOp with memory latency 5, but `bextr`/`blsi`/`blsr` memory forms become 2 uOps. Integration role: protects scalar integer scheduling and AGU/ALU resource splits for BMI1. Study note: `tzcnt` is modeled on ALU1/ALU2 rather than the fully distributed ALU usage seen in `andn`/`bls*`.
