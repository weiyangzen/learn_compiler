# Research: sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2-xfail.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2-xfail.s`
Expected-invalid-but-currently-accepted `rdhwr` test under the `mips5` directory. A visible study note is that the `RUN` line still uses `-mcpu=mips4`, which looks like a copy/paste inconsistency in the test harness. That mismatch is itself a risk because it weakens confidence in what ISA boundary the file is really exercising.
