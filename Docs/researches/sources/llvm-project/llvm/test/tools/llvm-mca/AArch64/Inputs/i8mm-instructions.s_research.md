# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/i8mm-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/i8mm-instructions.s`
This file targets the Int8 Matrix Multiply extension with `smmla`, `ummla`, `usmmla`, and dot-product-style mixed signedness forms (`sudot`, `usdot`). It includes both full-vector and indexed-lane encodings, which matters for decode coverage and for microarchitectural models that distinguish dot-product and matrix-multiply execution resources. The main risk is sparse sampling: it proves extension presence more than completeness.
