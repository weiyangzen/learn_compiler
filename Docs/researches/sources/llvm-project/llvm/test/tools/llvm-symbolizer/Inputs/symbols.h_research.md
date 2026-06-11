# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.h

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/symbols.h`
Purpose: Shared header for building `symbols.so`, a multi-TU symbol-lookup test library.

Important symbols/configuration: Declares `global_01`, `func_01`, `func_02`, and template `func_03(T)`.

Dependencies: Included by C++ parts; build recipe compiles mixed C/C++ into a shared object with debug info.

Integration role: Centralizes declarations so symbolizer tests can exercise globals, functions, statics, templates, and cross-TU naming.

Risks: Template is header-defined, so instantiation points matter in the generated debug info.

Study notes: The comments define how the final shared object is meant to be produced.
