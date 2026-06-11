# Research: sources/llvm-project/llvm/test/MC/ARM/neon-add-encoding.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-add-encoding.s`
Purpose: large NEON add-family regression covering `vadd`, `vaddl`, `vaddw`, `vhadd`, `vrhadd`, `vqadd`, `vaddhn`, `vraddhn`, plus many two-operand aliases. Dependencies/integration: it tests pure encoding normalization on Cortex-A8, with repeated alias cases ensuring the printer/parser canonicalize omitted destination operands correctly; the main risk is alias explosion across `d/q` forms and signed/unsigned/FP width variants.
