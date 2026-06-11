# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.h`
Defines `X86TTIImpl`, the X86 `TargetTransformInfo` implementation layered on `BasicTTIImplBase<X86TTIImpl>`. It exposes the target-specific cost model surface used by vectorization, inlining, instruction combining, reduction planning, masked-memory legality, address-cost modeling, and intrinsic simplification.

Important state is `ST` (`X86Subtarget`), `TLI` (`X86TargetLowering`), and `InlineFeatureIgnoreList`, a curated `FeatureBitset` of subtarget/tuning bits ignored for inline-compatibility decisions because they do not change ABI/intrinsic surface or are only performance knobs.

Dependencies are deep into LLVM IR and codegen cost infrastructure: `TargetTransformInfo`, `BasicTTIImpl`, `X86TargetMachine`, `X86Subtarget`, `X86TargetLowering`, `InstCombiner`, `ScalarEvolution`, `FastMathFlags`, and vector/type utilities. Integration role is central: many X86 optimization heuristics are declared here and defined elsewhere against this API contract.

Risk/study notes: this header is only declarations, so behavior depends on `.cpp` definitions not shown. The inline-compatibility ignore list is especially sensitive: if a feature with ABI or semantic impact is mistakenly ignored, cross-function inlining decisions can become unsound.
