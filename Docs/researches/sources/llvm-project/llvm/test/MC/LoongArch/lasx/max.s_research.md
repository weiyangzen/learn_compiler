# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/max.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/max.s`
Purpose: verifies signed/unsigned vector max instructions and their immediate forms (`xvmax.*`, `xvmaxi.*`, `xvmax.*u`, `xvmaxi.*u`). Role: protects both register and immediate comparator families across widths. Study note: signed immediates vs unsigned immediates are intentionally mixed here.
