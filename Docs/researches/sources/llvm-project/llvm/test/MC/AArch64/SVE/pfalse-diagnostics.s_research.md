# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/pfalse-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/pfalse-diagnostics.s`
Purpose: diagnostic checks for `pfalse`. It enforces `.b`-only typing and valid predicate-as-counter aliases only up to `pn15.b`. Study note: this file captures both regular predicate and `pn` alias validation.
