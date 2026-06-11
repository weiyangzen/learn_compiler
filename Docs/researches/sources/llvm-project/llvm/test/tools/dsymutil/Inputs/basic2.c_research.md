# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic2.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/basic2.c`
Purpose: companion dsymutil input source providing globals, statics, and a noinline function. Important symbols: `baz`, `private_int`, `unused_data`, `unused1`, `inc`, and `foo(int)` that uses external `bar` and volatile `val`. Integration: compiled into multiple dsymutil fixtures, including a custom line-table variant mentioned in comments. Risks/study notes: mixes dead and live entities, which is useful for strip/dead-code/debug-map coverage.
