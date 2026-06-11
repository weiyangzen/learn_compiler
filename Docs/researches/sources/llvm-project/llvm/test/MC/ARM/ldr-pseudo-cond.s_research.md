# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond.s`
Purpose: ELF counterpart to the Darwin conditional `ldr` pseudo test. Important sections `a`, `b`, `c` and labels `f0`..`f2` exercise conditional constant-pool loads and `mov`/`movw` rewrites with `.Ltmp` locals. Integration role is pseudo lowering under condition codes for ELF syntax and section handling.
