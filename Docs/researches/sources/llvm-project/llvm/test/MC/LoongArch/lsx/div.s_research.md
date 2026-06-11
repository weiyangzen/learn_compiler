# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/div.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/div.s`
Validates signed and unsigned LSX vector divide instructions across widths: `vdiv.*` and `vdiv.*u`. Integration role: backend opcode tables and disassembler aliases for signed/unsigned families; risk is no divide-by-zero semantic testing since this is MC-only.
