# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part4.c

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part4.c`
Purpose: Another C TU mirroring part3 with different static state and exported `func_07`.

Important symbols/configuration: `static_var = 5`, `static_func(int)` increments state, `func_07(int)` increments before delegating.

Dependencies: Plain C linkage.

Integration role: Supplies another TU-local C static namespace and a distinct external symbol.

Risks: Same local names across TUs again test source/file disambiguation.

Study notes: Behavior differs slightly from part3, but symbolizer mostly cares about symbol placement.
