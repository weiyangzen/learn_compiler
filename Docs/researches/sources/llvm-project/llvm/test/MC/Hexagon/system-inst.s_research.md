# Research: sources/llvm-project/llvm/test/MC/Hexagon/system-inst.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/system-inst.s`
Broad encoding test for Hexagon system/cache/control instructions under `hexagonv65`. Important mnemonics include cache ops (`dcclean*`, `l2*`), software/system controls (`swi`, `wait`, `resume`, `start`, `brkpt`), TLB ops, special-register moves, and a final check that `swi` being `isSoloAX` still allows the packet shown; it integrates as privileged/system ISA MC coverage. Risk is heterogeneity: many subsystems share one file, so study by cache, TLB, control-flow/system, and special-register groups.
