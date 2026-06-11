# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-clwb.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-clwb.s`
Same structure as `clflushopt`, but for `clwb (%rax)` with a different modeled latency (`5` instead of `2`) and otherwise identical side-effect/load/store characterization. Integration role is keeping cache-writeback scheduling distinct from flush-opt while reusing the same port-pressure pattern. Study note: equal resource pressure with different latency implies the model treats retirement timing, not backend occupancy, as the main difference.
