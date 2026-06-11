# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-test.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/split-dwarf-test.cpp`
Purpose: Simpler split-DWARF source used to build normal and `-fno-split-dwarf-inlining` variants.

Important symbols/configuration: Same inline `f2()` pattern as above; comments provide two build commands.

Dependencies: Clang++ split-DWARF support.

Integration role: Supplies paired binaries for testing inline-debug behavior differences.

Risks: Expected symbolization differs with `-fno-split-dwarf-inlining`; tests depend on that flag’s exact effect.

Study notes: Use this when the test needs easier reproducibility than the `.cc` variant.
