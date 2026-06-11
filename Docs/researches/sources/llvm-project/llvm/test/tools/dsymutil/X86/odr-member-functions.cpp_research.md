# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-member-functions.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-member-functions.cpp`
Classic-linker ODR/member-function test for `struct S` with overloaded `foo` and templated `baz`. It ensures normal member declarations are reused from the first CU, while implicitly generated template instantiations can force a fresh structural type emission.
