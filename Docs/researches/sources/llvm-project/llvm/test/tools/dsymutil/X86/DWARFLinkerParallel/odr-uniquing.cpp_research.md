# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-uniquing.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-uniquing.cpp`
Broad parallel ODR test covering nested types, namespaces, typedefs, unions, and anonymous namespaces, with both `--verify` and structural `dwarfdump` checks. It documents what should be uniqued across duplicated objects versus what intentionally remains per-CU, especially anonymous-namespace classes.
