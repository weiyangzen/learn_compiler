# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/coff-exports.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/coff-exports.cpp`
Purpose: Source used to build a COFF executable with exported symbols.

Important symbols/configuration: Macro `EXPORT` expands to `__declspec(dllexport)`; exported `foo()` and `main()`, with `foo()` marked `noinline`.

Dependencies: `clang-cl`, `lld-link`, `puts`.

Integration role: Provides symbolizer input for PE/COFF export-table resolution.

Risks: Export behavior is linker/ABI-sensitive; tests assume exact decorated export names from this source shape.

Study notes: `bar()` is unexported but reaches exported `foo()`.
