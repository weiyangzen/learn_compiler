# Research: sources/llvm-project/llvm/test/MC/VE/VCMP.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VCMP.s`
Vector unsigned compare family `vcmpu.l/w` with partial and masked forms. Dependencies mirror `VADD.s`; role is protecting compare opcode mapping and alias canonicalization. Study note: compare files use the same `lo/up/full` structure as arithmetic files.
