# Research: sources/llvm-project/llvm/test/MC/Mips/mips32/abiflags.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32/abiflags.s`
Object-format test for `.MIPS.abiflags` emission under baseline MIPS32; `llvm-mc` and `llvm-readobj` are both in the visible pipeline, and the file checks both emitted assembly (`.module fp=32`) and the raw section payload bytes. Key configuration is the single directive `.module fp=32`; risk is high brittleness because section index, exact 24-byte layout, and byte dump are all asserted literally.
