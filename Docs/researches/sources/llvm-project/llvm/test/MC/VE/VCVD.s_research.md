# Research: sources/llvm-project/llvm/test/MC/VE/VCVD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VCVD.s`
Vector convert double-from-single `vcvt.d.s` with optional mask and `%vix` handling. Dependencies are vector conversion opcode tables and mask parsing; role is baseline vector FP conversion coverage. Study note: these conversion files often use `%v63/%v60/%vm2` to show nontrivial field packing.
