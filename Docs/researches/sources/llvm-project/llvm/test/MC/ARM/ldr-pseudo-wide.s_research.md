# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-wide.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-wide.s`
Purpose: tests `ldr.w =...` pseudo syntax: ignored in ARM, preserved in Thumb2, rejected in pre-Thumb2. Important symbols are functions `f1`..`f3`, constant and symbol loads, and pooled `.Ltmp` / `Ltmp` values. Integration role is width suffix handling on pseudo-instructions; study note: it separates pseudo width semantics from ordinary instruction width semantics.
