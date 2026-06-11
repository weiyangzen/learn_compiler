# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-zero-lat-movs.s

Source group: `group-007051-04ce85608bf9`
Grouped report: `Docs/researches/groups/group-007051-04ce85608bf9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3-zero-lat-movs.s`
- Purpose: verifies that zeroing and move-like instructions are modeled on Neoverse-V3 as zero-latency, 1-uOp operations with minimal throughput cost.
- Important visible configuration: `RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=neoverse-v3 -instruction-tables < %s | FileCheck %s`. The instruction set under test includes integer zeroing (`mov x1, #0`, `mov x1, xzr`, `mov w1, #0`, `mov w1, wzr`), FP zero moves (`fmov h1/s1/d1, wzr/xzr`), vector zero immediates (`movi d1, #0`, `movi v1.2d, #0`), and plain register moves (`mov w1, w2`, `mov x1, x2`).
- Dependencies: `llvm-mca`, `FileCheck`, AArch64 instruction lowering/printing, and the Neoverse-V3 resource model.
- Integration role: focused regression test for a specific modeling invariant: these moves should consume no modeled execution resources beyond a single uOp and should report latency `0`, throughput `0.10`, and no resource pressure.
- Visible assertions:
  - Every instruction has `#uOps = 1`, `Latency = 0`, `RThroughput = 0.10`.
  - `MayLoad`, `MayStore`, and side-effect columns are blank for all entries.
  - The resource table enumerates all V3 units, but both “Resource pressure per iteration” and “Resource pressure by instruction” are entirely `-`, confirming the model treats these as zero-pressure renames/zeroing moves.
- Risks:
  - Small but sensitive: if the backend reclassifies one instruction variant differently from the others, this test will catch it immediately.
  - The file assumes all listed zeroing forms are equivalent from the model’s perspective; that is an intentional policy assertion, not just documentation.
- Study notes:
  - This is a compact sanity check for rename-path/zero-register optimizations in the Neoverse-V3 model.
  - The inclusion of both zeroing forms and ordinary register moves shows the test is asserting more than “moves from zero registers are cheap”; it also expects plain `mov w1, w2` / `mov x1, x2` to be zero-latency in this model.
