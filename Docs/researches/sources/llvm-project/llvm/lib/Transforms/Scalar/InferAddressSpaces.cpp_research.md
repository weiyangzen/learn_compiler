# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/InferAddressSpaces.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InferAddressSpaces.cpp`

- **Purpose:** Infers when generic/flat pointers actually always point to one specific address space, then rewrites address expressions and users to exploit target-specific memory spaces.
- **Important symbols/configuration:** `AssumeDefaultIsFlatAddressSpace` can force AS0 flat behavior for testing. `UninitializedAddressSpace` is the top lattice element. Core maps are `ValueToAddrSpaceMapTy` (definition-level inference) and `PredicatedAddrSpaceMapTy` (use-level inference from `assume` predicates).
- **Key implementation pieces:**
  - Recognition: `isAddressExpression()` and `getPointerOperands()` cover arguments, `phi`, `bitcast`, `addrspacecast`, `gep`, `select`, `ptrmask`, and some `inttoptr` patterns.
  - Safety around ptr-int casts: `isNoopPtrIntCastPair()`, `getIntToPtrPointerOperand()`, `collectIntToPtrPointerOperand()`, with TTI hooks for preserved bits/no-op AS casts.
  - Data-flow inference: `collectFlatAddressExpressions()` builds a postorder over the relevant use-def slice; `inferAddressSpaces()` iterates to fixed point; `updateAddressSpace()` performs lattice joins and consults `AssumptionCache` via `getPredicatedAddrSpace()`.
  - Rewriting: `clone*WithNewAddressSpace()`, poison placeholders for cyclic PHIs, `rewriteWithNewAddressSpaces()`, and specialized user rewriting for memory ops and intrinsics.
- **Dependencies/integration:** Strongly target-dependent: relies on `TargetTransformInfo` for flat AS, assumed/predicated AS, no-op AS casts, preserved masks, intrinsic rewriting. Also uses `AssumptionCache`, optional `DominatorTree`, `ValueTracking`, and `ValueMapper`. Both legacy and new-PM wrappers preserve CFG; new PM also preserves `DominatorTreeAnalysis` on change.
- **Risks/constraints:** Conservative on constants and non-flat-to-non-flat casts, selective intrinsic support, vector `inttoptr` rejection, and subtle poison-cycle repair in rewritten PHI graphs. Correctness depends heavily on target hooks matching real pointer-bit semantics.
- **Study notes:** The two-phase design from the file header is accurate: first infer through a lattice, then rewrite with cycle-breaking poison. The predicated-AS path from `assume` is a notable extension beyond simple def-use inference.
