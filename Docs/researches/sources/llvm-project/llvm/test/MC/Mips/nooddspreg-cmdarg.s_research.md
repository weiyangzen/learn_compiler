# Research: sources/llvm-project/llvm/test/MC/Mips/nooddspreg-cmdarg.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/nooddspreg-cmdarg.s`
- Purpose/coverage: tests command-line `+fp64,+nooddspreg` behavior, expecting no `.module nooddspreg` in assembly, specific `.MIPS.abiflags` bytes in O32, and explicit errors for ABIs where `-mno-odd-spreg` is unsupported.
- Notes: This is both metadata and command-line validation coverage. The invalid cases make clear that nooddspreg is ABI-constrained, not merely an instruction-selection preference.
