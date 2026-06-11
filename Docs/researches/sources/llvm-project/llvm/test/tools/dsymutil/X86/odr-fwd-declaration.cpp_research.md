# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration.cpp`
Three-file test for ODR evolution from forward declaration to complete definition of `struct S` through typedef chains `Sptr` and `Sptrptr`. It validates that later complete definitions replace earlier declarations in shared type references without breaking prior uses.
