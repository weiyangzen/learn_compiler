# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-directive-xword.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-directive-xword.s`
Purpose: verify `.xword` directive availability depends on target kind. It must error on 32-bit `sparc` and succeed on `sparc64` and `sparcv9`; integration role is directive legality by object model.
