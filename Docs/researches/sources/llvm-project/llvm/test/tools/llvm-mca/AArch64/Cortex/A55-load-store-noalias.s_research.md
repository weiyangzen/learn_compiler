# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-store-noalias.s

Source group: `group-007015-61245603e898`
Grouped report: `Docs/researches/groups/group-007015-61245603e898_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-store-noalias.s`
Purpose: companion regression test showing the same load/store sequence under `llvm-mca --noalias=true`, where memory operations are allowed to overlap more aggressively.

Important symbols/configuration:
- `RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55 -timeline --iterations=3 --noalias=true`.
- Instruction stream is identical to the aliasing test:
  - `str`, `str`, `ldr`, `nop`, `ldr`, `ldr`
- Key expected global difference: `Total Cycles: 16` instead of `25`, with `IPC/uOps Per Cycle` increasing to `1.13`.

Dependencies:
- Same dependencies as the aliasing variant: Cortex-A55 resource model, `llvm-mca` memory scheduling, `FileCheck`.
- Assertions show local instruction properties unchanged; only cross-instruction overlap changes.

Integration role:
- Provides A/B validation for the `--noalias` option on the same microbenchmark.
- Ensures `llvm-mca` can model optimistic no-alias scheduling independently of load/store resource counts.

Risks:
- Because the file is nearly identical to the aliasing case, drift between the pair is easy if one is updated without the other.
- As with the companion test, this is a synthetic same-address case; it demonstrates option behavior, not broader alias heuristics.

Study notes:
- The most important comparison point is not instruction info but the compressed timeline.
- This pair is a clean regression harness for memory-dependence policy: same uops/resources, different whole-block schedule.
