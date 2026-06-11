# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/valid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/valid.s`
Primary positive test for `mips5`, structurally very similar to the MIPS4 valid file but with MIPS5-specific acceptance such as `luxc1` and `suxc1`. It covers aliases, 64-bit arithmetic/memory, indexed FP accesses, fused FP operations, exact encodings, and `%hi/%lo` relocation syntax, making it a broad parser/encoder/printer regression suite. Because of its similarity to `mips4/valid.s`, a key study note is to watch for accidental divergence or duplicated expectations that mask real ISA differences.
