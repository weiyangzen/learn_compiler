# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/discrim.c

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/discrim.c`
Purpose: Small C program intended to emit DWARF line-table discriminators.

Important symbols/configuration: `foo()` contains a single-line `if (do_mul) x *= v; else x /= v;`, a classic discriminator generator under optimized profiling-friendly debug info.

Dependencies: Clang with `-gmlt -fdebug-info-for-profiling -O2`.

Integration role: Input source for verbose symbolizer tests that inspect discriminator-bearing line info.

Risks: Discriminator emission depends on optimization/debug flags.

Study notes: The one-line branch is the reason this file exists.
