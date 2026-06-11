# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/branch.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/branch.s`
This file exercises Xtensa branch encodings across the major branch formats: register-register, register-immediate, and zero-test branches. Important symbols are the branch families (`ball`, `bbc`, `bbci`, `beq`, `beqi`, `beqz`, `bge`, `bgei`, `bgeui`, `blt`, `blti`, `bltui`, `bne`, `bnei`, `bnez`) and the local label `LBL0`. Integration role: encoder and branch-fixup form selection for core control flow. Risk is immediate-domain sensitivity, since some branch immediates are not linear ranges but constrained constant classes.
