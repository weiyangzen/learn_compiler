# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-test.cc

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-test.cc`
Purpose: Source for a manually assembled split-DWARF executable test.

Important symbols/configuration: `f2()` is inline/always_inline and calls `f1()`; `main()` calls `f2()`. Comments describe a manual `clang -###`, `cc1`, `objcopy`, and `ld` workflow with a custom compilation dir.

Dependencies: Clang internals and manual artifact staging.

Integration role: Generates a carefully controlled split-DWARF layout for symbolizer tests.

Risks: Reproduction is manual and brittle; comments are essential.

Study notes: `.cc` vs `.cpp` here corresponds to a different artifact-generation path.
