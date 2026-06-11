# Research: sources/llvm-project/llvm/test/MC/VE/VCMS.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VCMS.s`
Vector signed word max/min family (`vmaxs.w.*`, `vmins.w.*`) with `.sx/.zx`, alias spellings, partial forms, and masks. Role is a dense alias+opcode test for vector word comparisons/reductions. Risk is higher than average because many spellings are intended to collapse to the same encoding.
