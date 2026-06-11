# Research: sources/mold/third-party/xxhash/tests/bench/Makefile

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/Makefile`
Purpose: build rules for the standalone benchmark program `benchHash`. Important configuration: default `-O3`, C99/C++ compilation, specialized targets for `-m32`, AVX2, AVX512, and hardware-support builds; links via `$(CXX)` because of mixed C/C++ sources. Dependencies: objects from `main.c`, `bhDisplay.c`, `benchHash.c`, `benchfn.c`, `timefn.c`, plus inline-included `xxhash.h` from `hashes.h`. Integration role: performance characterization tool separate from `xxhsum -b`. Risks/study notes: architecture flags are unconditional per target and may fail on unsupported compilers/CPUs.
