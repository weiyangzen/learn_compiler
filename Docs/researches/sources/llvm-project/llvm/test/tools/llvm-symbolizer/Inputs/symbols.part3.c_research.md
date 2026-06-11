# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part3.c

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part3.c`
Purpose: C TU contributing static/local symbols and exported `func_06`.

Important symbols/configuration: `static_func(int)`, `static_var = 0`, and `func_06(int)` that forwards to the static helper.

Dependencies: Plain C linkage.

Integration role: Adds C, not C++, symbols to the shared object for cross-language symbolization coverage.

Risks: Internal static names collide conceptually with part4 but remain TU-local.

Study notes: Very small fixture for static C function lookup.
