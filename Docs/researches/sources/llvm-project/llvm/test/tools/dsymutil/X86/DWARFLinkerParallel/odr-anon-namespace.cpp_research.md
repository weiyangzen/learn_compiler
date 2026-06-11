# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-anon-namespace.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-anon-namespace.cpp`
Two-object ODR test where anonymous-namespace type `C` should not be over-uniqued across compile units; `#line 42` deliberately perturbs FILE1. The integration point is parallel DWARF type uniquing, with the known compatibility risk called out in comments.
