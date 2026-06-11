# Research: sources/llvm-project/llvm/tools/llvm-c-test/include-all.c

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-c-test/include-all.c`
Purpose: compile-only check that the public `llvm-c` headers can all be included together without warnings/errors. Important symbols: just the include list. Dependencies: nearly the entire C API surface. Integration role: header hygiene guard, not a runtime test. Study note: the `FIXME` indicates the list is manually maintained and can drift from the real public header set.
