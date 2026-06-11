# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32r2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32r2.s`
Same `eretnc` feature-gating check, but against `-mcpu=mips32r2`. Integration role is to ensure r5 privilege/control additions do not back-propagate into r2.
