# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp

Source group: `group-006684-8bc89d7e70d8`
Grouped report: `Docs/researches/groups/group-006684-8bc89d7e70d8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp`
Purpose: rewrites GEPs to separate constant byte offsets from variable addressing expressions, improving common-subexpression reuse and allowing backends to fold `base + immediate` more effectively. Optional `LowerGEP` mode further lowers multi-index GEPs into chains of single-index pointer adds.

Important symbols/configuration:
- CLI flags:
  - `disable-separate-const-offset-from-gep`: hard-disable the pass.
  - `reassociate-geps-verify-no-dead-code`: unit-test-only dead-code check.
- `ConstantOffsetExtractor`: recursive expression walker/rebuilder that finds a reassociable constant within a GEP index expression and produces a new “index without constant offset”.
- Key extractor methods: `Find`, `Extract`, `find`, `canTraceInto`, `distributeCastsAndCloneChain`, `removeConstOffset`, `applyCasts`.
- `SeparateConstOffsetFromGEP`: main implementation with `splitGEP`, `reorderGEP`, `lowerToSingleIndexGEPs`, `accumulateByteOffset`, `canonicalizeArrayIndicesToIndexSize`, `reuniteExts`.
- Dominator-based CSE helpers: `DominatingAdds`, `DominatingSubs`, `findClosestMatchingDominator`.

Dependencies:
- Requires `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, and lazily accessed `TargetTransformInfo`.
- Uses `DataLayout` extensively for pointer index widths, sequential strides, struct field offsets, object sizes.
- Uses `PatternMatch` for post-pass `reuniteExts` peepholes.
- `MemoryBuiltins`/`ValueTracking` support legality reasoning such as underlying object size and non-negativity.

Integration role:
- This is an address-calculation normalization pass intended to unblock later CSE/LICM/CodeGenPrepare and improve backend addressing mode formation.
- `splitGEP` handles both ordinary GEP indices and ptradd-like constant offsets already present in the base operand.
- New PM preserves CFG analyses only; the transform rewrites instructions but does not change control flow.

Risks:
- Correctness relies on nuanced no-wrap/inbounds reasoning. The code carefully recomputes `GEPNoWrapFlags` after extraction; preserving too much would miscompile.
- `ConstantOffsetExtractor` only traces through `add`, `sub`, and disjoint `or`, with detailed sext/zext/trunc rules; unsupported algebraic shapes simply bail out.
- Scalable indexed types are skipped because “constant” offsets are not truly constant there.
- `reorderGEP` and `canReorderAddSextToGEP` rely on object-size and non-negativity proofs; these are intentionally conservative.
- `lowerToSingleIndexGEPs` may create “uglygep” chains; profitability is partly delegated to later passes and TTI legality checks.

Study notes:
- There are two distinct optimizations here: extracting byte offsets, and reuniting previously distributed `sext`s (`sext(a)+sext(b)` back to `sext(a+b)` when dominated by an `nsw` add/sub).
- `Extract` also reports `PreservesNUW`, allowing the caller to decide whether reassociation invalidates unsigned-wrap guarantees.
- The pass processes reachable blocks in reverse postorder, then performs a dominator-tree walk for `reuniteExts`, so its cleanup/canonicalization story is split into two phases.
