# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-clear-upper-regs.s

Source group: `group-007052-c7dd11fa722d`
Grouped report: `Docs/researches/groups/group-007052-c7dd11fa722d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-clear-upper-regs.s`
- Purpose: checks whether partial FP/SIMD writes are modeled as clearing upper bits before later SVE use, by pairing loads or `insr` with `add z0.*`.
- Important symbols/config: ten `LLVM-MCA-BEGIN/END` regions (`FPR8-bit` through `insr`); `RUN` uses `--timeline --timeline-max-iterations=4`, so this is both a throughput and dependency/forwarding test.
- Visible behavior: all `ldr`/`ld1` variants feeding `add z0.d, z0.d, z0.d` have the same model: load `1` uOp, latency `6`, throughput `0.33`; SVE `add` `1` uOp, latency `2`, throughput `0.50`. The `insr` case is much heavier: `2` uOps, latency `5`, throughput `1.00`, and much longer queue waits.
- Dependencies/integration role: depends only on in-file assembly snippets plus `llvm-mca`/`FileCheck`; it guards llvm-mca’s register dependency model across FPR, AdvSIMD, and SVE register views on Neoverse V3AE.
- Risks/study notes: timeline checks are fragile because they encode exact stage timing. The repeated identical results across `b/h/s/d/q` and `ld1` widths are the point: upper-lane clearing is expected to remove size-dependent false dependencies, while `insr` remains serializing and materially worse.
