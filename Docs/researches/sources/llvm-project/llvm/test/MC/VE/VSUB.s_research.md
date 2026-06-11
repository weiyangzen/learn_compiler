# Research: sources/llvm-project/llvm/test/MC/VE/VSUB.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VSUB.s`
Vector unsigned subtract `vsubu.l/w` with partial and mask forms. Role is the unsigned counterpart to `VSBS/VSBX`. Study note: like other vector unsigned word ops, the `.w` form canonicalizes through `pvsubu.lo`.
