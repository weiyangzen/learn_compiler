# Research: sources/llvm-project/llvm/test/MC/VE/VMAXS.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VMAXS.s`
Vector reduction max/min on word elements: `vrmaxs.w.fst/lst.{sx,zx}` and `vrmins.w.fst/lst.{sx,zx}` with masks. Dependencies are reduction-direction, signedness, and mask encoding bits. Role is a dense reduction-family coverage file. Risk is alias/canonicalization churn.
