# Research: sources/llvm-project/llvm/test/MC/Mips/cnmipsp/valid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cnmipsp/valid.s`
Purpose: positive Octeon+ coverage, effectively `cnmips/valid.s` plus `saa` and `saad`. Important symbols/configuration: same large Octeon matrix and explicit encodings for `saa $2, ($5)` and `saad $2, ($5)`. Integration role: ensures the Octeon+ feature layer adds instructions without disturbing base Octeon encodings; risk is feature gating or memory-operand parsing regressions.
