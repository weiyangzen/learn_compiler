# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/dead-stripped.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/dead-stripped.cpp`
Classic-linker counterpart to the parallel dead-strip test: same namespace `N` pattern, but checks are phrased around keeping DIE shells while removing `DW_AT_location` and frame-base info from dead entities. It validates old-linker behavior rather than type-unit output.
