# Research: sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-emit-after-unreachable.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-emit-after-unreachable.s`
Purpose: regression test for preserving `else` emission after `return` made the branch unreachable. Important symbol is `foo`; `FileCheck` validates the printed `else` still appears between `return` and `end_if`. Risk: narrow printer regression test. Study note: it documents stack-polymorphic unreachable state should not suppress structural control tokens.
