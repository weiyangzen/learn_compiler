# Research: sources/llvm-project/mlir/test/lib/IR/TestBuiltinDistinctAttributes.cpp

## Purpose
This file tests deterministic creation of MLIR `DistinctAttr` values by deriving a new distinct attribute from an input distinct attribute during a function walk.

## Important APIs/Data Structures
- `DistinctAttributesPass` is an `OperationPass<func::FuncOp>` registered as `test-distinct-attrs`.
- It reads `distinct.input` attributes and writes `distinct.output`.
- The central API is `DistinctAttr::create(distinctAttr.getReferencedAttr())`.

## Control Flow
For each function, the pass walks nested operations. If an operation has `distinct.input`, the pass creates a new distinct wrapper around the referenced attribute and attaches it as `distinct.output`.

## Dependencies
The file depends on the local `TestDialect.h`, builtin attributes, pass infrastructure, and the function dialect type available through the test dialect include context.

## Integration Points
`registerTestBuiltinDistinctAttributes()` exposes the pass to tests that run in parallel and compare distinct attribute numbering or printing.

## Risks
The pass assumes the input attribute is already a valid `DistinctAttr`. It does not validate threading behavior itself; deterministic behavior must be asserted by test output.

## Test/Build Signals
Expected signals are stable printed distinct attributes across repeated or parallel runs and successful compilation with builtin attribute support.
