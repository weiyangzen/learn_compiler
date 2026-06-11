# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-store-alias.s

Source group: `group-007015-61245603e898`
Grouped report: `Docs/researches/groups/group-007015-61245603e898_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-load-store-alias.s`
Purpose: regression test for load/store alias handling when alias analysis is enabled in `llvm-mca` (`-noalias=false`), motivated by `PR50483`.

Important symbols/configuration:
- `RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a55 -timeline --iterations=3 -noalias=false`.
- Test program:
  - two `str x1, [x10]`
  - three `ldr` from the same address, with one `nop`
- Comment states intent explicitly: loads and stores should not overlap when aliasing is assumed possible.

Dependencies:
- Depends on `llvm-mca` memory-dependence/alias scheduling behavior, not just raw resource modeling.
- Uses Cortex-A55 load/store units: stores hit `CortexA55UnitSt`, loads hit `CortexA55UnitLd`, `nop` uses branch unit in the report.

Integration role:
- Confirms conservative ordering when repeated accesses target the same base/address and aliasing is not suppressed.
- The timeline and total cycle count (`25`) are the key integration checks; they demonstrate extra serialization versus the noalias variant.

Risks:
- Semantic intent relies on `llvm-mca`’s alias approximation for identical address expressions; any policy change can alter timing without changing instruction-local stats.
- Test only exercises one-address exact-alias case, so it is narrow.

Study notes:
- Best read together with the `--noalias=true` companion file: identical instruction mix, same per-instruction latencies/resources, but worse global throughput because memory overlap is blocked.
- Useful for separating “resource cost” from “memory ordering policy” in `llvm-mca`.
