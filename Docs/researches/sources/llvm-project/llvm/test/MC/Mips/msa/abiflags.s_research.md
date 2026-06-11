# Research: sources/llvm-project/llvm/test/MC/Mips/msa/abiflags.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/abiflags.s`
- Purpose/coverage: checks `.MIPS.abiflags` section bytes for MSA-enabled assembly with `.module fp=32` and `.set fp=64`.
- Notes: Unlike the generic ABI-flag tests, this one verifies raw section data bytes, not just decoded fields, making it more ABI-binary specific. It shows that MSA participation affects emitted metadata paths even though the source file itself contains only directives.
