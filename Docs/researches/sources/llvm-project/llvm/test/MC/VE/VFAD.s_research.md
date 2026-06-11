# Research: sources/llvm-project/llvm/test/MC/VE/VFAD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFAD.s`
Vector floating add family: `vfadd.d`, canonical `vfadd.s`, and partial `pvfadd.lo/up` forms with masks. Role is baseline vector FP arithmetic coverage and alias normalization (`vfadd.s` disassembles through `pvfadd.up`/`lo` forms). Risk is moderate because precision and partial-lane mode share opcode space.
