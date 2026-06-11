# Research: sources/llvm-project/llvm/test/MC/VE/LD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/LD.s`
General scalar load-family test: `ld`, `ldu`, `ldl.sx/zx`, `ld2b.sx/zx`, `ld1b.sx/zx` across absolute, base, index, and base+index addressing. Dependencies are address parser and width/sign variant encoders; integration role is foundational memory-access coverage. Study note: opcode low bytes cleanly encode element size and signedness.
