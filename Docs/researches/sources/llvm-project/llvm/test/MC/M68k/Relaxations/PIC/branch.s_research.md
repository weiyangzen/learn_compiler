# Research: sources/llvm-project/llvm/test/MC/M68k/Relaxations/PIC/branch.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/PIC/branch.s`
Tests PIC object-layout branch relaxation for `bra`, showing tight, relaxed, and zero-distance cases under `--position-independent`. Important study point: `-show-encoding` still shows the initial short form while final object layout may relax it.
