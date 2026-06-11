# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-pubnames.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-pubnames.s`
Purpose: verifies `.debug_pubnames` dumping in DWARF64 format. The hand-built header carries DWARF64 mark, 64-bit unit offset/size, then two name tuples (`foo`, `bar`). Dependency is pubnames parser and 64-bit field handling. Study note: small fixture, but it covers an older section format still encountered in toolchains.
