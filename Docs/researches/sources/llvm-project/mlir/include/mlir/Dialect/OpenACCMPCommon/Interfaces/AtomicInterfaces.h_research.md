# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACCMPCommon/Interfaces/AtomicInterfaces.h

## Purpose

`AtomicInterfaces.h` declares the C++ surface for common atomic operation interfaces shared by OpenACC and OpenMP dialect operations. It is a thin wrapper around TableGen-generated declarations.

## Important APIs and Data Structures

- The generated include `mlir/Dialect/OpenACCMPCommon/Interfaces/AtomicInterfaces.h.inc` provides the actual interface classes.
- Included MLIR headers provide operation definitions, arithmetic dialect types used by generated verifier code, and control-flow interfaces used to inspect region terminators.
- The interfaces generated from the matching `.td` file include read, write, update, capture, and compare atomic operation interfaces in namespace `mlir::accomp`.

## Control Flow

This header has no executable control flow. During compilation, it includes dependencies first and then imports the generated declarations. Client dialect operation classes include this header to attach or query the common atomic interfaces.

## Dependencies

It depends on `mlir/Dialect/Arith/IR/Arith.h`, `mlir/IR/OpDefinition.h`, `mlir/Interfaces/ControlFlowInterfaces.h`, and the generated `AtomicInterfaces.h.inc`. The generated include is produced from `AtomicInterfaces.td` by the MLIR interface TableGen build.

## Integration Points

OpenMP and OpenACC dialect headers can include this wrapper rather than depending directly on generated files. It makes atomic interface names available to operation definitions, verifier implementations, pattern rewrites, and generic utilities that operate on directive-style atomic regions.

## Risks

The wrapper must include every dependency referenced by generated default implementations; missing includes can cause fragile compile failures in downstream translation units. Its include guard name is shared-common specific, so duplicate guard drift with generated includes would be risky.

## Test and Build Signals

Build signals include successful compilation of dialect headers that include `AtomicInterfaces.h` and successful generation of `AtomicInterfaces.h.inc`. Test signals come indirectly from verifier and parser tests for OpenACC/OpenMP atomic operations that depend on the interface methods.
