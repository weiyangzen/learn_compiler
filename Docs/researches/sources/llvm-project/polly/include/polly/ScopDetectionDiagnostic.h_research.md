# Research: sources/llvm-project/polly/include/polly/ScopDetectionDiagnostic.h

## Purpose

`ScopDetectionDiagnostic.h` declares the diagnostic model used when SCoP detection rejects a candidate region. It groups failures by reason, stores enough context for debug messages and user remarks, and provides emission helpers.

## Important APIs and Data Structures

- `BBPair`, `getBBPairForRegion`, `getDebugLocations`, and `emitRejectionRemarks` connect regions and logs to optimization remarks.
- `enum class RejectReasonKind` provides LLVM-style RTTI categories for CFG, affinity, loop bounds, function calls, aliases, memory access simplicity, type compatibility, and other causes.
- `RejectReason` is the abstract base with `getRemarkName`, `getRemarkBB`, `getMessage`, `getEndUserMessage`, and `getDebugLoc`.
- `RejectLog` stores `RejectReasonPtr` entries for one region.
- Concrete reports include invalid terminator, irreducible region, unreachable exit, indirect predecessor, undef/invalid conditions, non-affine branch/access, variant base pointer, loop bound/no-exit/multiple-exit/partial-latch failures, function call, alias, inttoptr, alloca, unknown instruction, entry block, unprofitable region, non-simple memory access, and incompatible type.

## Control Flow

During detection, invalid checks instantiate a concrete report and append it to the region's `RejectLog`. Later, detection can print logs or call `emitRejectionRemarks`, which emits optimization remarks using the region delimiters and debug locations.

## Dependencies

The header uses LLVM loop info, debug locations, instructions, basic blocks, regions, SCEVs, alias sets, values, types, raw streams, and optimization-remark infrastructure. It intentionally captures pointers and snapshots needed for later reporting.

## Integration Points

`ScopDetection.h` includes this header and uses `RejectLog` in each `DetectionContext`. User-facing missed-optimization diagnostics depend on these classes, and tests can match remark names/messages for specific rejection causes.

## Risks

Diagnostics must not dereference stale IR pointers after transformations. Messages should balance internal precision and user clarity; `getEndUserMessage` exists for that reason. Missing or overly broad reject categories make debugging detection behavior harder. Alias reports snapshot pointer values, so snapshot timing matters.

## Test and Build Signals

Tests should verify rejection logs for representative invalid regions and check optimization remarks when failure tracking is enabled. Build signals include changes to LLVM `DebugLoc`, `OptimizationRemarkEmitter`, `AliasSet`, or region APIs.
