# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-anon-namespace.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-anon-namespace.cpp`
Classic-linker analogue of the parallel anonymous-namespace ODR test. It checks that each CU’s variable `c` points at the correct per-file anonymous `C` rather than an over-uniqued shared type.
