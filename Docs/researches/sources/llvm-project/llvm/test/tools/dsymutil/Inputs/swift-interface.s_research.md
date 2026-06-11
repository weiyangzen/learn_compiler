# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/swift-interface.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/swift-interface.s`
Reduced x86_64 Mach-O assembly for an empty Swift program with imported modules `Foo`, `Swift`, `Foundation`, and `_Concurrency`, encoded in DWARF as `DW_TAG_module`/`DW_TAG_imported_module`. It tests dsymutil handling of parseable Swift interface import paths; fragile points are the exact debug-string offsets and nonstandard LLVM DWARF attributes.
