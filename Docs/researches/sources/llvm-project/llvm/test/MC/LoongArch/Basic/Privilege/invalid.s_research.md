# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/invalid.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Privilege/invalid.s`
Negative privilege-ISA test checking `csrxchg` register restrictions, LA64-only `iocsrrd.d/iocsrwr.d` gating, and `lddir` uimm8 range enforcement. It integrates as parser/feature validation for privileged instructions. Risk is low.
