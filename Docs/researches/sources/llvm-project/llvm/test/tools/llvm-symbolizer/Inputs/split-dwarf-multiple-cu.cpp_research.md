# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-multiple-cu.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-multiple-cu.cpp`
Purpose: Source for a split-DWARF artifact containing multiple compilation units after LLVM IR linking.

Important symbols/configuration: `f2()` always-inline wrapper around external `f1()`, `f3()` calls `f2()`. Build comments create another TU and link LLVM IR before final split-DWARF object generation.

Dependencies: Clang++, `llvm-link`.

Integration role: Tests symbolizer behavior when a split-DWARF object represents merged CUs.

Risks: Multiple-CU structure is produced by the pipeline, not obvious from the source.

Study notes: Another build-procedure-driven fixture.
