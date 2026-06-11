# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic3.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic3.c`
Purpose: third companion dsymutil input source. Important symbols: global `volatile int val`, `unused2`, static `inc`, and noinline `bar(int)` that may recurse back through external `foo`. Integration: pairs with `basic1.c/basic2.c` to create linked binaries with cross-TU call relationships. Risks/study notes: simple control flow but enough to exercise cross-unit references.
