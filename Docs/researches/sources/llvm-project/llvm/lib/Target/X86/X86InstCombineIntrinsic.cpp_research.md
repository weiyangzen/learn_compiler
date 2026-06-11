# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstCombineIntrinsic.cpp

Source group: `group-006620-f60f99d7e7ae`
Grouped report: `Docs/researches/groups/group-006620-f60f99d7e7ae_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstCombineIntrinsic.cpp`
- Purpose: X86-specific InstCombine entrypoints and helpers for rewriting target intrinsics into simpler IR, target-independent LLVM intrinsics, constants, or reduced-demand forms.
- Important symbols:
  - `getNegativeIsTrueBoolVec`, `getBoolVecFromMask`: normalize X86 sign-bit masks into `<N x i1>` style conditions.
  - `simplifyX86MaskedLoad` / `simplifyX86MaskedStore`: convert X86 masked memory intrinsics to generic `masked.load` / `masked.store` when masks are recognizable; zero-mask cases fold away entirely.
  - `simplifyX86immShift`, `simplifyX86varShift`: lower many packed shift intrinsics to generic `shl/lshr/ashr` when range facts or constants make semantics match.
  - `simplifyX86pack`, `simplifyX86pmulh`, `simplifyX86pmadd`, `simplifyX86movmsk`, `simplifyX86insertps`, `simplifyX86extrq`, `simplifyX86insertq`, `simplifyX86pshufb`, `simplifyX86vpermilvar`, `simplifyX86vpermv`, `simplifyX86vpermv3`, `simplifyTernarylogic`, `simplifyX86FPMaxMin`: large collection of intrinsic-specific canonicalizations.
  - `X86TTIImpl::instCombineIntrinsic`: main dispatcher over many X86 intrinsic IDs.
  - `X86TTIImpl::simplifyDemandedUseBitsIntrinsic` and `simplifyDemandedVectorEltsIntrinsic`: demanded-bits / demanded-elements hooks for X86 intrinsics.
- Dependencies: `X86TargetTransformInfo.h`, `IntrinsicInst`, `IntrinsicsX86`, `KnownBits`, `InstCombiner`, `PatternMatch`, `DataLayout`, `KnownFPClass`, generic IR builders and constant folders.
- Integration role: sits between X86 frontend/lowering-produced intrinsics and later generic optimization/codegen; it preserves X86 semantics where needed but tries to expose plain IR so other passes can optimize further.
- Risks:
  - Semantics are delicate around out-of-range shifts, lane-local behavior, scalar-in-vector intrinsics, NaN/Inf/subnormal/negative-zero handling, and `undef` vs zero behavior.
  - Many transforms depend on backend limitations called out in TODOs; enabling broader lowering too early could regress codegen.
  - `simplifyTernarylogic` is intentionally conservative and contains a very large truth-table mapping that is easy to break.
- Study notes:
  - Read the file as helper clusters, then the `instCombineIntrinsic` switch.
  - Track when helpers return replacement values vs mutate/erase instructions.
  - The demanded-bits/elts hooks are as important as full rewrites; they prune unused lanes/bits without changing opcode.
