# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-bitcount-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-bitcount-encoding.s`
Thumb-2 NEON test for unary bit-count style operations: `vcnt.8`, `vclz.i*`, and `vcls.s*`. It exercises both `d` and `q` encodings and shows that element-size suffixes change opcode fields even for logically similar ops. Its integration role is straightforward parser/encoder coverage for “vector integer unary” instructions with low ambiguity.
