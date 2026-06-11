# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration2.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration2.cpp`
Variant ODR test for nested forward declarations inside `struct A`, covering pointer, reference, and pointer-to-member references to `A::B`. The core risk surface is correct upgrade from declaration-only `B` to a complete nested definition while keeping surrounding type identities stable.
