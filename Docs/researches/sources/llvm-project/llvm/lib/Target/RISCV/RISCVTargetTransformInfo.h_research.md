# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.h

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetTransformInfo.h`
Purpose: declaration surface for `RISCVTTIImpl`, the RISC-V-specific `BasicTTIImplBase` specialization.

Important symbols/configuration:
- State: `const RISCVSubtarget *ST`, `const RISCVTargetLowering *TLI`.
- Private helpers declared here mirror the `.cpp` organization: estimated VL, RVV opcode costing, constant-pool load cost, static address generation, slide shuffle cost.
- Public overrides cover essentially all major TTI hooks: vectorization support, memory op legality/cost, shuffle/scalarization/cast/arithmetic/reduction cost, register classes, addressing mode preference, memcmp expansion, operand sinking, select-like treatment, outlining attribute filtering, intrinsic combining.
- Inline legality policies:
  - `supportsScalableVectors` requires `V` plus minimum VLEN at least one RVV block.
  - `preferTailFoldingOverEpilogue` / `getPreferredTailFoldingStyle` prefer EVL-based tail folding when RVV exists.
  - `preferEpilogueVectorization` is explicitly disabled.
  - `isLegalMaskedLoadStore` / `isLegalMaskedGatherScatter` gate on RVV, alignment, fixed-length-via-RVV policy, and legal element types.
  - `forceScalarizeMaskedGather/Scatter` on RV64 without EEW=64 vector index support.
  - `getVPLegalizationStrategy` whitelists supported VP intrinsics.

Dependencies:
- Couples LLVM TTI API to `RISCVSubtarget`, `RISCVTargetLowering`, `RISCVVType`, and RISC-V opcode/feature predicates.
- Includes inline backend policy, not just declarations, so changes here directly affect optimizer legality queries.

Integration role:
- Defines the contract the rest of LLVM uses to ask “can/should I do this on RISC-V?”
- Header-level inline methods encode fast legality answers used broadly without going through the `.cpp`.

Risks:
- Header embeds policy decisions that must stay consistent with lowering and legalization; mismatch can cause invalid transforms or missed optimization.
- VP support is explicit allowlist-based, so new VP intrinsics require deliberate maintenance.
- Register-count/class answers are simplified abstractions and may hide calling-convention or mask-register subtleties.

Study notes:
- Treat this file as the capability map; the `.cpp` supplies the quantitative model.
- The most consequential inline pieces are scalable-vector enablement, masked memory legality, VP legalization, and reduction/vectorization legality.
