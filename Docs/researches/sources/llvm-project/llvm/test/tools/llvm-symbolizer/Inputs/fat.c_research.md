# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/fat.c

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/fat.c`
Purpose: Source to build a multi-architecture object containing per-arch unique symbol names.

Important symbols/configuration: Preprocessor selects one empty function name per target macro: `x86_64h_function`, `x86_64_function`, `armv7em_function`, `armv7m_function`, `armv7_function`.

Dependencies: Clang multi-arch compile.

Integration role: Lets symbolizer tests validate slice selection in fat binaries by looking for architecture-specific symbol names.

Risks: Entire test relies on correct predefined architecture macros.

Study notes: The function bodies are irrelevant; only names matter.
