# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/move.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/move.s`
This file tests Xtensa move and conditional-move instructions: `moveqz`, `movgez`, `movi`, `movltz`, and `movnez`. It covers both `RRR` and immediate forms and anchors one large negative literal (`movi a1, -2048`). Integration role: encoder coverage for value-transfer and conditional move semantics. Study note: conditional moves are register-only here; compare with boolean/FP files for predicated variants using boolean registers.
