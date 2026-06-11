# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/BDCE.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/BDCE.cpp`
- Purpose: bit-tracking dead code elimination based on `DemandedBits`, plus small canonicalizations when only some bits matter.
- Important symbols: `clearAssumptionsOfUsers`, `bitTrackingDCE`, and statistics `NumRemoved`, `NumSimplified`, `NumSExt2ZExt`.
- Core logic: removes instructions deemed dead by `DemandedBits` or trivially dead with zero demanded bits, rewrites `sext` to `zext` when extension bits are unused, simplifies `and/or/xor` with constant masks when masked bits are irrelevant, and zeroes dead integer operands.
- Dependencies: `DemandedBitsAnalysis`, pattern matching, `IRBuilder`, and local cleanup helpers such as `salvageDebugInfo`.
- Integration role: function pass preserving CFG analyses only.
- Risks/study notes: the pass proactively drops poison-generating annotations on downstream users after trivialization, which is crucial for correctness. It only reasons about integer or integer-vector values; non-integer uses are intentionally skipped.
