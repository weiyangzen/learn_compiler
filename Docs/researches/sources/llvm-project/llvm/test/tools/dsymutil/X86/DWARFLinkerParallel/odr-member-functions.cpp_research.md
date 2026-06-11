# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-member-functions.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-member-functions.cpp`
Three-variant parallel ODR test around `struct S`, overloaded inline `foo`, non-inline `bar`, and template `baz`. It checks that an artificial type unit owns canonical member declarations and that later CUs reference the right specifications and inlined abstract origins.
