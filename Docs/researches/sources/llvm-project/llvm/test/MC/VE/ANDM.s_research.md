# Research: sources/llvm-project/llvm/test/MC/VE/ANDM.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/ANDM.s`
Tests vector-mask logical `andm` with `%vm` operands, including boundary mask registers `%vm0`, `%vm15`. Dependencies are VE mask-register parsing and encoding tables; role is keeping mask-register lane-order field placement stable. Study note: these mask-only files are useful for distinguishing `%vm` encoding from `%v` vector encoding.
