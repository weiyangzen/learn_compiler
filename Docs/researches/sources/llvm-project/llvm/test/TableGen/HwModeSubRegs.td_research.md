# Research: sources/llvm-project/llvm/test/TableGen/HwModeSubRegs.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeSubRegs.td`
Purpose: verifies hw-mode-sensitive register/subregister metadata generation. Important symbols are `ModeVT`, `RegInfoByHwMode`, `sub_even`, `sub_odd`, `XPairs`, `XPairsClass`; dependency is register-info generation. Integration role: checks per-mode spill sizes, alignments, covered-by-subregs, and subreg offset/size emission. Risk/study note: smaller and more focused than `HwModeBitSet.td`, useful as a local reference for register tuple behavior.
