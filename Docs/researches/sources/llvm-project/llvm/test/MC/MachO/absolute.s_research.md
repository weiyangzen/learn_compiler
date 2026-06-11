# Research: sources/llvm-project/llvm/test/MC/MachO/absolute.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/absolute.s`
Purpose: symbol table test for `.set` and `=` expressions on Mach-O x86_64, distinguishing section-relative vs absolute results. `foo_set1`/`foo_equals` remain section symbols with `AltEntry` when based on `_foo + const`, while `foo_set2`/`foo_equals2` become `Abs` due to `_foo - _bar + const`; globals preserve the same distinction. Study note: this file documents Mach-O symbol-kind semantics for assigned expressions, which affects dead-strip and alternate-entry flags.
