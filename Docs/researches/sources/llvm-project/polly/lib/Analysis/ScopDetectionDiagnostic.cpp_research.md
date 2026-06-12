# Research: sources/llvm-project/polly/lib/Analysis/ScopDetectionDiagnostic.cpp

## Purpose

`ScopDetectionDiagnostic.cpp` implements diagnostic objects and remark emission for SCoP detection failures. It converts internal rejection kinds into statistic counters, debug-printable messages, end-user optimization remarks, source locations, and associated basic blocks.

The file is a support layer for `ScopDetection.cpp`: detection decides that a region is invalid and records a `RejectReason`; this file defines how those reasons are counted and reported.

## Important APIs and Data Structures

- `RejectStatistics[]` maps `RejectReasonKind` values to LLVM `Statistic` entries under the `polly-detect` debug type.
- `RejectReason::RejectReason(RejectReasonKind K)` records the rejection kind and increments the corresponding statistic.
- `RejectReason::getDebugLoc`, `RejectReason::Unknown`, and virtual methods implemented by subclasses provide default and specific source locations.
- `RejectLog::print(raw_ostream &, int)` prints indexed rejection messages.
- `getBBPairForRegion(const Region *R)` returns the region entry/exit pair used as a key for detection contexts and remarks.
- `getDebugLocations(const BBPair &, DebugLoc &Begin, DebugLoc &End)` walks reachable blocks from entry to exit and finds the earliest/latest stable debug locations.
- `emitRejectionRemarks(const BBPair &, const RejectLog &, OptimizationRemarkEmitter &ORE)` emits a region-level missed remark, one missed remark per rejection reason, and an invalid-region-end remark.
- Report classes include CFG reports (`ReportInvalidTerminator`, `ReportUnreachableInExit`, `ReportIndirectPredecessor`, `ReportIrreducibleRegion`), affine/control reports (`ReportUndefCond`, `ReportInvalidCond`, `ReportUndefOperand`, `ReportNonAffBranch`, `ReportNoBasePtr`, `ReportUndefBasePtr`, `ReportVariantBasePtr`, `ReportDifferentArrayElementSize`, `ReportNonAffineAccess`), loop reports (`ReportLoopBound`, `ReportLoopHasNoExit`, `ReportLoopHasMultipleExits`, `ReportLoopOnlySomeLatches`), memory/call reports (`ReportFuncCall`, `ReportNonSimpleMemoryAccess`, `ReportAlias`, `ReportIncompatibleType`), and other reports (`ReportIntToPtr`, `ReportAlloca`, `ReportUnknownInst`, `ReportEntry`, `ReportUnprofitable`).
- Each report class provides some combination of `getRemarkName`, `getRemarkBB`, `getMessage`, `getEndUserMessage`, `getDebugLoc`, and `classof`.

## Control Flow

When detection rejects a candidate, `ScopDetection::invalid<ReportTy>` constructs one of these report objects and stores it in a `RejectLog`. Construction increments the per-kind statistic immediately.

If failure reporting is enabled, `ScopDetection::emitMissedRemarks` iterates cached detection contexts and calls `emitRejectionRemarks` for logs with errors. `emitRejectionRemarks` computes the region's debug span, emits a general `RejectionErrors` missed remark at the beginning, emits each report using its own remark name/location/basic block when available, then emits `InvalidScopEnd` at the region exit or entry for top-level regions with no exit.

String formatting is localized in report methods. Most internal `getMessage` strings are more compiler-oriented and include IR snippets or pointer names; several `getEndUserMessage` methods provide shorter user-facing explanations for optimization remarks. If a subclass does not override `getEndUserMessage`, it inherits the default behavior from the header-side class hierarchy.

## Dependencies

This file depends on `polly/ScopDetectionDiagnostic.h` for class declarations and rejection kinds. LLVM dependencies include `Statistic`, `AliasSetTracker`, `LoopInfo`, `OptimizationRemarkEmitter`, `RegionInfo`, `ScalarEvolution`, `BasicBlock`, CFG traversal helpers, `DebugLoc`, `DiagnosticInfo`, `Instruction`, `Value`, and `raw_ostream`.

It is coupled to `ScopDetection.cpp` through the exact `RejectReasonKind` ordering. The `RejectStatistics[]` array is indexed by `static_cast<int>(K)`, so the array and enum must remain synchronized.

## Integration Points

- `ScopDetection.cpp` instantiates these reports through the `invalid<ReportTy>` template and uses `lookupRejectionLog`/`emitMissedRemarks` to surface them.
- `ScopGraphPrinter.cpp` indirectly benefits from the same rejection logs through `regionIsInvalidBecause`, which returns the first report's message for DOT cluster labels.
- LLVM optimization remarks are emitted through `OptimizationRemarkMissed` with debug type `polly-detect`.
- LLVM statistics expose rejection counts, enabling tests or debug builds to track why SCoP candidates were rejected.

## Risks

- The statistic array relies on enum ordering. Adding, removing, or reordering `RejectReasonKind` without updating `RejectStatistics[]` can miscount or access the wrong statistic.
- Some report messages concatenate IR values, SCEVs, or names; changes in LLVM printing can affect tests that match exact diagnostics.
- `getDebugLocations` performs a graph walk from entry to exit and skips the exit block. Regions with unusual control flow or missing debug locations may produce fallback/no-location remarks.
- Several messages contain typos or terse wording, such as the `ReportIntToPtr` string, which may leak into tests or user diagnostics.
- `ReportAlias` snapshots alias-set pointers, assuming the referenced LLVM IR remains valid when diagnostics are emitted.
- End-user and internal messages are not uniformly overridden. Some rejection classes may expose implementation-heavy text in remarks.

## Test and Build Signals

- Diagnostic tests should enable failure tracking and optimization remarks, then check remark names such as `InvalidTerminator`, `NonAffBranch`, `LoopBound`, `FuncCall`, `Alias`, `Entry`, `Unprofitable`, and `IncompatibleType`.
- Tests should verify both located and unlocated diagnostics, including the final `InvalidScopEnd` remark.
- Statistic-sensitive tests should cover at least one rejection in each broad category: CFG, affine/access, loop, memory/call, and other.
- Build compatibility depends on LLVM diagnostic, alias-set, and debug-location APIs; changes to `OptimizationRemarkEmitter` or `Statistic` construction are likely compile-break points.
- Source-location behavior should be tested with blocks that have stable debug locations and with IR lacking debug metadata.
