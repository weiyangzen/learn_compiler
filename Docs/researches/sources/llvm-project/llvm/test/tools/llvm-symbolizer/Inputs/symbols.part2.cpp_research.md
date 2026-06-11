# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part2.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part2.cpp`
Purpose: Second C++ TU with its own static state and another public function set.

Important symbols/configuration: TU-local `static_var = 4`, static helper `static_func_01`, public `func_02(int)` and `func_05(int)`.

Dependencies: `symbols.h`; uses template `func_03`.

Integration role: Provides another namespace of identical static identifiers in a different TU, helpful for file-qualified symbol locations.

Risks: Same static names as part1 are intentional; tests must disambiguate by file/scope, not symbol text alone.

Study notes: `func_05` mirrors `func_04(int)` structure for comparison.
