# Research: sources/llvm-project/mlir/include/mlir/Reducer/ReductionPatternInterface.h

## Purpose
This header exposes the generated C++ dialect interface for reducer pattern collection.

## Important APIs/Data Structures
It forward declares `RewritePatternSet`, includes `mlir/IR/DialectInterface.h` and `mlir/Reducer/Tester.h`, then includes the generated `DialectReductionPatternInterface.h.inc` file.

## Control Flow
Client code includes this header, obtains generated interface classes, and implements the interface on dialects. Reducer passes query dialects for the interface and call the generated virtual hooks to populate rewrite patterns.

## Dependencies
It depends on the dialect interface framework, `Tester`, and the TableGen output generated from `DialectReductionPatternInterface.td`.

## Integration Points
It bridges the TableGen interface definition and reducer implementations. Dialect libraries use it to advertise simplification patterns to mlir-reduce.

## Risks
Generated include files must exist before compiling users. Forward declaration of `RewritePatternSet` is enough for declarations, but implementation files adding patterns need full rewrite headers. Interface implementations must link with the dialect libraries that own their patterns.

## Test/Build Signals
Build tests should include this header from a dialect implementation. Functional tests should verify that a dialect implementing the generated interface is discoverable and contributes patterns to mlir-reduce.
