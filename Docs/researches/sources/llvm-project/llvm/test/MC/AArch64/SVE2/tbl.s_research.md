# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbl.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/tbl.s`
Purpose: positive test for `tbl` over `.b/.h/.s/.d` using exactly `{ zN, zN+1 }` table lists. Risks are mostly encoding-literal drift and assembler acceptance of the constrained list shape.
