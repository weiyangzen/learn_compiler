# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/dummy-debug-map.map

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/dummy-debug-map.map`
Shared fake x86_64 debug map with entries for `1.o` through `4.o` and symbols including `__Z3foov`, template `baz<int>`, and function-local statics. It underpins many dsymutil tests; the important configuration is that missing files/symbols are tolerated, so tests can extend this map opportunistically.
