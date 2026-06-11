# Research: sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it-generation.s`
Purpose: extensive behavioral spec for automatic IT block synthesis in Thumb when `-arm-implicit-it=always` is enabled. Important symbols are many sections `test1`..`test99` covering block sizing, opposite conditions, labels, section/ISA/CPU/FPU flushes, explicit `it`, branch-like termination, 16-bit ALU flag-setting interactions, directives, `.rept`, and EOF flush. Integration role is high-level state machine validation for implicit IT tracking; main risk is brittleness because many unrelated parser/encoder changes can alter exact emitted instruction forms.
