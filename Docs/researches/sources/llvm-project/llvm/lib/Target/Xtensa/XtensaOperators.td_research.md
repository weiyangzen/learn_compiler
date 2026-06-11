# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperators.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperators.td`
- Declares Xtensa-specific SDNode type profiles and custom DAG operators.
- Important symbols: `Xtensa_call`, `Xtensa_callw8`, `Xtensa_ret`, `Xtensa_retw`, `Xtensa_pcrel_wrapper`, `Xtensa_brjt`, `Xtensa_select_cc`, `Xtensa_srcl`, `Xtensa_srcr`, `Xtensa_movsp`, `Xtensa_rur`, FP compare nodes, `Xtensa_select_cc_fp`, `Xtensa_madd/msub/movs`.
- Dependencies: consumed by lowering code and instruction patterns in `XtensaInstrInfo.td`.
- Integration role: semantic glue between LLVM ISD and Xtensa-specific pseudos/real ops.
- Risks: type profiles enforce assumptions like pointer-typed call operands and `i32` control immediates; mismatches show up as selection/legalization issues rather than local compile errors.
- Study notes: cross-reference every custom op here with its lowering site in `XtensaISelLowering.cpp` and its pattern/pseudo in `XtensaInstrInfo.td`.
