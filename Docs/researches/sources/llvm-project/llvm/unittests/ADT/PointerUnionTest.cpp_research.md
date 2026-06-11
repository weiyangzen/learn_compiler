# Research: sources/llvm-project/llvm/unittests/ADT/PointerUnionTest.cpp

Source group: `group-007223-631ab1ac3b8f`
Grouped report: `Docs/researches/groups/group-007223-631ab1ac3b8f_research.md`

## `sources/llvm-project/llvm/unittests/ADT/PointerUnionTest.cpp`
- Purpose: extensive coverage for `PointerUnion`, from classic fixed-width unions to newer variable-width multi-tier tag encoding, plus regressions around nested unions and tag masking.
- Important symbols/config: `PU`, `PU3`, `PU4`, `PU2Tier`, `PU3Tier`, `pointer_union_detail::computeExtendedTags`, `useFixedWidthTags`, `getOpaqueValue/getFromOpaqueValue`, dense-map usage, and the `OverClaimWrapper` regression case for nested tag preservation.
- Dependencies/integration: depends on `PointerUnion.h`, `DenseMap.h`, and LLVM cast utilities; the tests show `PointerUnion` participates in `isa`/`cast`/`dyn_cast` and as a `DenseMap` key.
- Risks/study notes: this file is the clearest visible spec for tag encoding invariants; the nested-union regression and multi-tier tests show that masking must respect minimum available low bits, not over-claimed traits, or inner discriminators can be corrupted.
