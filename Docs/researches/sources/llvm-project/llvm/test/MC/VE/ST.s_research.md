# Research: sources/llvm-project/llvm/test/MC/VE/ST.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/ST.s`
General scalar store-family test: `st`, `stu`, `stl`, `st2b`, `st1b` across absolute and indexed addresses. Dependencies are address parser and width/store opcode tables; role is the store-side counterpart of `LD.s`. Study note: absolute `32767` checks larger positive displacement handling.
