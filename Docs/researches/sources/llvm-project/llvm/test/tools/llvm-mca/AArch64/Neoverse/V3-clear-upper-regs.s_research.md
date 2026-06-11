# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-clear-upper-regs.s

Source group: `group-007049-73f61951ae0c`
Grouped report: `Docs/researches/groups/group-007049-73f61951ae0c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-clear-upper-regs.s`
- Purpose: checks whether partial FP/SIMD writes are modeled so that subsequent SVE `add z0...` instructions can proceed with the expected timing, effectively probing upper-lane clearing/forwarding behavior on Neoverse V3.
- Important configuration: `llvm-mca` runs with `--timeline --timeline-max-iterations=4`; the file is divided into named `LLVM-MCA-BEGIN/END` regions (`FPR8-bit`, `FPR16-bit`, `FPR32-bit`, `FPR64-bit`, `FPR128-bit`, several `SIMD64-bit-*`, and `insr`).
- Important symbols/data: each region pairs a producer (`ldr`, `ld1`, or `insr`) with a dependent SVE `add`; the checks assert instruction counts, cycles, resource pressure, timeline traces, and average wait times. Most load-based regions are identical at 1 uOp load + 1 uOp add, but `insr z0.s, w0` is special: 2 uOps, worse throughput, and much longer queueing.
- Dependencies: depends on timeline output stability from `llvm-mca`, V3 resource names, and correct handling of overlapping FP/SIMD/SVE register state in the backend model.
- Integration role: this test guards subtle cross-register-class semantics that ordinary throughput tests would miss; it exercises dependency clearing rather than just instruction cost tables.
- Risks/study notes: timeline tests are especially fragile because even harmless scheduler-printing changes break them; the repeated identical load cases suggest the main intent is equivalence across register widths, while `insr` is the contrast case showing nontrivial dependency cost.
