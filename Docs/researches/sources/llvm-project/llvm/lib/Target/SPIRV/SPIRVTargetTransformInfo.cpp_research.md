# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.cpp

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.cpp`
Purpose: implementation of the small SPIR-V-specific TTI hooks declared in the header.

Important symbols/configuration: `collectFlatAddressOperands()` only marks operand 0 of `llvm.spv.generic.cast.to.ptr.explicit` as a flat-address operand. `rewriteIntrinsicWithAddressSpace()` rewrites that intrinsic conservatively: if the replacement pointer’s address space differs from the intrinsic result type, it returns a null pointer of the destination address space instead of the new value. `isLegalMaskedGather()` and `isLegalMaskedScatter()` are gated solely on `SPV_INTEL_masked_gather_scatter`.

Dependencies/integration role: this code informs LLVM IR transforms how to treat SPIR-V intrinsics and whether certain vector memory idioms are legal for the active subtarget.

Risks/study notes: only one intrinsic is handled, so address-space-aware rewrites are intentionally narrow. The null-pointer fallback is safe but potentially lossy, so it is worth tracing callers when debugging unexpected flat-address rewrites.
