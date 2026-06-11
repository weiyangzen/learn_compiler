# Research: sources/llvm-project/llvm/test/MC/ARM/thumbv7em.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumbv7em.s`
Purpose: validates v7E-M-only `msr` operands with `_g` and `_nzcvqg` flag subsets, and rejects them on plain v7M. Important configuration is `thumbv7em` positive vs `thumbv7m` negative. Study note: the file isolates architectural expansion of APSR-related operand names.
