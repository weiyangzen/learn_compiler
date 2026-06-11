# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/tail-call.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/tail-call.cpp`
Call-site-entry fixture targeting tail calls: `func1()` tail-calls `func2()`, while `main()` performs a regular call to `func1()`, and attributes suppress undesired optimizations elsewhere. The key study point is how `noinline` and `disable_tail_calls` isolate one tail-call site for debug info.
