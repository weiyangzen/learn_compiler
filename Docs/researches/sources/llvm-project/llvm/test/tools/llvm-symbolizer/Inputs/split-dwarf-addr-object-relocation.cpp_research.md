# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-addr-object-relocation.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-addr-object-relocation.cpp`
Purpose: Split-DWARF source for address-object relocation tests.

Important symbols/configuration: `f2()` is `always_inline` and calls external `f1()`, then `f3()` calls `f2()`.

Dependencies: Clang split-DWARF build with explicit compilation dir.

Integration role: Produces debug info where relocations against address objects matter during symbolization.

Risks: Depends on inlining and split-DWARF lowering details.

Study notes: External `f1()` keeps linkage simple while still creating call/inlining metadata.
