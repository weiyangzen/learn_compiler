# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-rdseed.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-rdseed.s`
- Purpose: same pattern as `resources-rdrand.s`, but for `rdseed`.
- Important config/symbols: 16/32/64-bit forms are all 1 uOp, `100` latency, `0.17` throughput, side-effecting.
- Dependencies: Lunarlake `llvm-mca` scheduler model, checked with `FileCheck`.
- Integration role: keeps `rdseed` distinct from `rdrand`, even though the current model treats them identically.
- Risks: identical expectations can hide real hardware differences if the model later wants to split their behavior.
- Study notes: resource pressure matches `rdrand` exactly, so current backend treats both as equally serialized special operations.
