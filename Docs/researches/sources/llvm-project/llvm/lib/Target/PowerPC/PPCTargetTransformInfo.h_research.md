# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.h

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.h`
Declares `PPCTTIImpl`, the PPC specialization of `BasicTTIImplBase`. This is the interface surface consumed by LLVM’s analysis/transform pipeline.

Important symbols/configuration:
- Core state: `const PPCSubtarget *ST;` and `const PPCTargetLowering *TLI;`.
- Declares overrides for scalar costs, vector costs, masked memory legality, VP legalization, ABI compatibility, loop preferences, and target mem intrinsic recognition.
- `enum PPCRegisterClass { GPRRC, FPRRC, VRRC, VSXRC }` exposes PPC-specific register classes to TTI queries.
- `P9PipelineFlushEstimate` is declared as a private constant but not used in the visible subset.

Dependencies:
- Includes `PPCTargetMachine.h`, `TargetTransformInfo.h`, `BasicTTIImpl.h`, and `TargetLowering.h`.
- Tied tightly to LLVM TTI APIs and PPC backend subtarget/lowering objects.

Integration role:
- This header is the contract between generic LLVM optimization passes and the PPC cost/legality implementation in the `.cpp`.
- Constructor binds the instance to a concrete `Function` and subtarget.

Risks:
- The class surface is large; behavior is distributed across many overrides, so missed overrides can silently fall back to generic cost models.
- Register-class naming and width APIs are PPC-specific and can affect generic vectorization/resource heuristics if inconsistent with backend reality.

Study notes:
- Compare this header against the `.cpp` to see which hooks PPC customizes versus which it inherits.
- `getPartialReductionCost` unconditionally returns invalid, signaling unsupported/custom handling for that cost query in this subset.
