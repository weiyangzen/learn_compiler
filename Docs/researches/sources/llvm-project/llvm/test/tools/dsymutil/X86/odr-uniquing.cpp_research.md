# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-uniquing.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-uniquing.cpp`
Classic/parallel `--no-odr` comparison test over duplicated objects containing `S`, `N::C`, `U`, `AliasForS`, and anonymous `AnonC`. It is the main behavioral spec for dsymutil’s type uniquing policy, including the explicitly non-uniqued union compatibility case.
