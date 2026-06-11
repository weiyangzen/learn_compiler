# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-dwp.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-dwp.cpp`
Purpose: Split-DWARF + `.dwp` aggregation source with nontrivial ranges.

Important symbols/configuration: `f2()` is inlined into `main()`, `gap()` is `nodebug` to create a hole in address coverage. Comments explain creating another TU to make `ranges_base` nonzero before running `llvm-dwp`.

Dependencies: Clang++, `llvm-dwp`, linker.

Integration role: Exercises symbolizer support for `.dwp` packages, `DW_AT_ranges`, contribution offsets, and nonzero `ranges_base`.

Risks: Strongly dependent on the documented multi-file build steps.

Study notes: `gap()` exists solely to perturb range encoding.
