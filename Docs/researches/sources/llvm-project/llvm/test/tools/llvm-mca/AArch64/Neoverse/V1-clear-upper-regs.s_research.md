# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-clear-upper-regs.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-clear-upper-regs.s`
- Purpose: timeline-based regression for whether partial GPR/FPR/SIMD writes on Neoverse V1 let a later full-width consumer proceed without long false dependencies.
- Key configuration: `llvm-mca ... --timeline --timeline-max-iterations=4 < %s`; multiple `LLVM-MCA-BEGIN/END` regions isolate scenarios such as `GPR32-bit`, `FPR8-bit`, `SIMD64-bit-*`, `ins`, and `lanewise-load`.
- Important symbols/data: narrow loads (`ldr w0/b0/h0/s0`, `ld1 {v0.*}`) followed by full-width `add`/`fadd`; `ins` is assembled as `mov v0.b[0], v1.b[1]`.
- Observed model: narrow scalar/vector loads still allow short steady-state loops (`41` or `44` total cycles for 100 iterations), suggesting the model treats them as clearing enough upper state for the following full-width op; `ins` degrades badly (`403` cycles) and lane-wise `ld1 { v0.b }[0]` is worst (`1003` cycles, `2` uOps), showing persistent dependency chains.
- Dependencies/integration: exercises both load pipelines and vector ALU pipelines plus the register-dependency logic in `llvm-mca`’s V1 model; this is more about forwarding/rename behavior than raw throughput.
- Risks/study notes: highly sensitive to dependency modeling and timeline formatting; the contrast between load forms and lane/insert forms is the main thing to remember.
