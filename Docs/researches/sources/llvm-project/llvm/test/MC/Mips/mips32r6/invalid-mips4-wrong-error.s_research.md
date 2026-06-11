# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4-wrong-error.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4-wrong-error.s`
Another minimal wrong-error file for `bc2tl`/`bc2fl` on `mips32r6`, framed as MIPS IV heritage. It serves the same parser-diagnostic role as the MIPS II wrong-error variant. The duplication suggests LLVM’s test suite tracks historical ISA buckets separately even when the visible symptom is identical.
