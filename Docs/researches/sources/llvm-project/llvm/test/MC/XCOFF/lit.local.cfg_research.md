# Research: sources/llvm-project/llvm/test/MC/XCOFF/lit.local.cfg

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/XCOFF/lit.local.cfg`
This local lit config gates the XCOFF MC tests on `PowerPC` target availability. It has no assembler logic, but it is important test infrastructure: without it, unsupported bots would fail for environmental reasons. Integration role is pure test selection. Study note: LLVM target-specific test trees often use this exact `config.root.targets` pattern.
