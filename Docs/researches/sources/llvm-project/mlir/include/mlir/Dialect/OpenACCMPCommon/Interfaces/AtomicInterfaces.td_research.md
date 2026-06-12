# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACCMPCommon/Interfaces/AtomicInterfaces.td

## Purpose

`AtomicInterfaces.td` defines shared MLIR operation interfaces for directive atomic operations used by OpenACC and OpenMP. It standardizes the shape and common verification logic for atomic read, write, update, capture, and compare operations.

## Important APIs and Data Structures

- `AtomicReadOpInterface` exposes `getX()`, `getV()`, and `verifyCommon()`, enforcing that source and destination addresses differ.
- `AtomicWriteOpInterface` exposes `getX()`, `getExpr()`, and `verifyCommon()`, checking pointer element type compatibility with the value being written.
- `AtomicUpdateOpInterface` exposes `getX()`, `getFirstOp()`, `isNoOp()`, `getWriteOpVal()`, `verifyCommon()`, and `verifyRegionsCommon()` for single-argument update regions.
- `AtomicCaptureOpInterface` exposes `getFirstOp()`, `getSecondOp()`, and `verifyRegionsCommon()` for capture regions containing two atomic operations plus a terminator.
- `AtomicCompareOpInterface` exposes `getX()`, `getFirstOp()`, `verifyCommon()`, `verifyRegionsCommon()`, and `verifyOperator()`.

## Control Flow

The file is declarative TableGen, but several interfaces embed default C++ verifier bodies. Read/write/update verification inspects operands and region arguments. Capture verification expects exactly three operations in the region and accepts only `{update, read}`, `{read, update}`, or `{read, write}` orderings with matching target address operands. Compare verification scans the region for supported comparison operations and validates integer, floating-point, or complex comparison predicates.

## Dependencies

It includes `mlir/IR/OpBase.td` and `mlir/Interfaces/ControlFlowInterfaces.td`. Default implementations reference MLIR types, `RegionBranchTerminatorOpInterface`, `Block::OpListType`, `dyn_cast`, `arith::stringifyCmpIPredicate`, and `arith::stringifyCmpFPredicate`; the C++ wrapper header supplies supporting includes.

## Integration Points

OpenACC/OpenMP atomic operation definitions attach these interfaces so common passes and verifiers can reason about atomics independent of dialect-specific operation names. The interfaces also give lowering and canonicalization passes a uniform way to identify no-op updates, write-like updates, capture forms, and compare regions.

## Risks

Verifier logic assumes region structure before indexing into the first block in several default methods; operation definitions must ensure region presence when calling those helpers. Predicate validation is string-based over operation names such as `arith.cmpi`, `llvm.icmp`, `arith.cmpf`, `llvm.fcmp`, and `fir.cmpc`, so support for new compare ops requires explicit updates. Mismatched pointer element typing can be missed for types that do not report an element type.

## Test and Build Signals

Build signals are successful generation of interface declarations/definitions from TableGen. Test signals include verifier tests for invalid same-location atomic reads, wrong write value types, update regions with wrong argument/yield shapes, invalid capture op sequences, and unsupported compare predicates.
