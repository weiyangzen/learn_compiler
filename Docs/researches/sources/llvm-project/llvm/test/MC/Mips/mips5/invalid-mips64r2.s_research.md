# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2.s`
Negative feature-gating file for MIPS64r2-style additions on `mips5`, including rotate instructions, `dsbh/dshd`, `di/ei`, `mfhc1/mthc1`, `pause`, `seb/seh/wsbh`, and the `madd/msub` integer family. It also retains selector-specific diagnostics for `mfc0/mtc0`. Integration role is broad ISA-version fencing; risk is duplication with neighboring files and many similar stderr expectations.
