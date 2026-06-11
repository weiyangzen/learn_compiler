# Research: sources/llvm-project/llvm/test/MC/Xtensa/float.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/float.s`
This is the main positive FP-extension suite, requiring both `+fp` and `+bool`. It covers scalar FP arithmetic, conversions, load/store forms, compare-to-boolean-register instructions, conditional moves on both integer and boolean conditions, and FP control/status registers `fcr` and `fsr`. Integration role: broad encoder coverage for the Xtensa FP ISA plus interaction with boolean registers. Study note: it is the richest Xtensa single-file sample for non-integer datapath instructions.
