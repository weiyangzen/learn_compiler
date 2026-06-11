# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile.s`
Positive COFF assembly test for call-graph profile dumping. It defines symbols `a`-`e` and three well-formed profile records in `.llvm.call-graph-profile`, expecting named `From`/`To` edges and weights `32`, `11`, and `20`. Risk is low; the section layout is simple and directly documents the format.
