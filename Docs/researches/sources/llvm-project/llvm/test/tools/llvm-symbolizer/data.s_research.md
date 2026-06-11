# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/data.s

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/data.s`
Purpose: Tests explicit `DATA` symbolization without debug info.

Important symbols/configuration: Defines data symbols `d1` (`.quad`, size 8) and `d2` (`.long`, size 4); checks output reports symbol name, offset, size, and `??:?` source.

Dependencies: `llvm-mc`, `llvm-symbolizer`, `FileCheck`.

Integration role: Baseline for data-mode symbolization when only symbol-table info exists.

Risks: No debug info means output contract is intentionally partial.

Study notes: Complements `code.s` by exercising the alternate lookup mode.
