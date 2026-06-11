# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/inlined-static-variable.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/inlined-static-variable.cpp`
Parallel-linker test for function-local statics in dead but inlined functions: `removed()` and `not_removed()` each own a static used through `foo()`. Expected output keeps variables `a` and `b` alive with `DW_OP_addr` locations even when their defining functions lack code ranges.
