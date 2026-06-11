# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5.s`
Proper feature-error test for MIPS V/paired-single functionality under `mips4`, including `add.ps`, conversion helpers, `mul.ps`, `pll/plu/pul/puu`, plus `luxc1/suxc1`. It uses a `mips64` triple, so this is specifically about ISA level, not pointer width. The study note is the distinction between this file and the wrong-error variant above: same rough feature area, but different current parser outcomes.
