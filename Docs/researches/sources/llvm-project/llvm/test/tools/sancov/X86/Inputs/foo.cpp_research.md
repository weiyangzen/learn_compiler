# Research: sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/foo.cpp

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/foo.cpp`
Purpose: auxiliary source used by sancov X86 tests. Important symbol: `__attribute__((noinline)) void foo()` printing `"foo\n"`, ensuring a distinct call target/basic block for coverage. Dependencies: `<stdio.h>`, `<string>` though only `printf` is used. Study note: the `noinline` attribute is essential for stable coverage site separation.
