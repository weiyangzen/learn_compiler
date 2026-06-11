# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/mte-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/mte-instructions.s`
This file exercises Memory Tagging Extension instructions for tag generation/arithmetic (`irg`, `addg`, `subg`, `gmi`, `subp/subps`) and tagged memory ops (`stg/stzg/st2g/stz2g`, `stgp`, `ldg/ldgm`, `stgm/stzgm`). It deliberately probes boundary immediates, SP/XZR usage, and all three addressing styles (offset, pre-index, post-index), which are exactly the places ISA legality bugs tend to hide. As a test input it provides strong encoding coverage, but it is feature-sensitive and any change in accepted SP/XZR rules or offset ranges will break many lines.
