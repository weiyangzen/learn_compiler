# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/pickve2gr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/pickve2gr.s`
Purpose: verifies vector-element extraction to GPR via `xvpickve2gr.{w,d,wu,du}`. Important detail: objdump prints canonical named GPR aliases for the destination register. Role: guards cross-register-class operand handling and width/signedness suffixes. Study note: lane-selector range diagnostics live in `invalid-imm.s`.
