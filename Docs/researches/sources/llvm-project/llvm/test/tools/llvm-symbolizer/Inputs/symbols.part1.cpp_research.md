# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part1.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.part1.cpp`
Purpose: One TU contributing globals, statics, overloads, and a public function to `symbols.so`.

Important symbols/configuration: Defines global `global_01`, TU-local `static_var`, static helper `static_func_01`, exported `func_01`, and overloaded `func_04()` / `func_04(int)` using template `func_03`.

Dependencies: `symbols.h`; cross-TU linkage via `global_01` and template instantiation.

Integration role: Gives symbolizer a mix of external and internal C++ symbols, including overload resolution cases.

Risks: Static names collide intentionally with other TUs’ statics, which is good for testing but easy to misread.

Study notes: `func_04` overloads are useful for demangling/location tests.
