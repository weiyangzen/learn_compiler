# Research: sources/llvm-project/llvm/test/DebugInfo/X86/gnu-public-names-multiple-cus-2.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/gnu-public-names-multiple-cus-2.s`
Purpose: verifies `.debug_gnu_pubnames` with multiple compile units prints distinct `unit_offset` values for each contribution. It uses two tiny `.debug_info` units and two corresponding `.debug_gnu_pubnames` headers with terminators only. Dependency is GNU pubnames section iteration over multiple contributions. Study note: the abbrev section is effectively a placeholder; the offsets are the real signal.
