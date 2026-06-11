# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ext.s`
Purpose: positive MC tests for SVE2 `ext` byte-lane extraction with legal vector-list syntax and immediate extremes (`#0`, `#255`). The `RUN` matrix verifies assembly with `+sve2`/`+sme`, rejection without the feature, round-trip object disassembly, and `<unknown>` under `-sve2`. Integration role is encoding lock-in for list-form instructions; risk is narrow sample coverage because only `.b` forms and two immediates are exercised. Study note: `--no-print-imm-hex` is used so FileCheck sees decimal immediates consistently.
