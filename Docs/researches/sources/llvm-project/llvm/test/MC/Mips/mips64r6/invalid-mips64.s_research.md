# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips64.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips64.s`
- Purpose/coverage: negative MIPS64r6 test for removed/restricted MIPS64 instructions and aliases such as `addi`, `daddi`, `dadd`, `dsub*`, `jalx`, HI/LO moves, conditional moves (`movf/movn/movt/movz` and FP variants), `mult*`, `dmult*`, and trap-immediate forms.
- Notes: This is broader than `invalid-mips3.s`, covering both 64-bit arithmetic aliases and legacy control/HI-LO behavior. Comments again note `ddiv*`/`div*` re-encodings are covered elsewhere, which matters when following semantic continuity across ISA revisions.
