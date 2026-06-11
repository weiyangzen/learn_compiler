# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzihintpause-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintpause-aliases-valid.s`
Purpose: alias test for `pause`. Important symbols/config: `pause` must print as `fence w, 0` with `-M no-aliases`, and as `pause` otherwise; acceptance also works without `+zihintpause` per psABI note. Dependencies/integration: checks both assembler and objdump alias tables; risk/study note: primarily a policy/pretty-print regression.
