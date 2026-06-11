# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d.s`
Positive encode/disassemble coverage for `st3d`, with bytes pinned for register-offset (`lsl #3`) and VL-immediate forms. It serves the same integration role as the other positive structured-store files, but for three-register `.d` stores and their canonical `{ zN.d - zM.d }` disassembly.
