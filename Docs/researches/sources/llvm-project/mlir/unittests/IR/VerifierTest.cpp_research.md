# Research: sources/llvm-project/mlir/unittests/IR/VerifierTest.cpp

## Purpose
`VerifierTest.cpp` checks that the MLIR verifier rejects operations, attributes, operands, names, locations, and block arguments that mix objects from different `MLIRContext` instances.

## Important APIs and Data Structures
`verify`, `MLIRContext`, `OperationState`, `Operation::create`, `UnknownLoc`, `FileLineColLoc`, `Region`, `Block`, `NamedAttribute`, `IntegerType`, `StringAttr`, and diagnostic handlers.

## Control Flow
The helper pattern creates two contexts, builds an operation or block component using the wrong context, registers a diagnostic capture handler on the owning context, runs `verify`, and checks failure plus a specific diagnostic substring. Each test isolates one cross-context object category.

## Dependencies
Depends on MLIR verifier, block/region/operation support, builtin attributes and types, diagnostics, and GoogleTest.

## Integration Points
Context ownership is fundamental to MLIR uniquing and thread-safety assumptions. The verifier protects parsers, builders, and transformations from silently assembling invalid mixed-context IR.

## Risks
A missed context check can leave invalid IR that later crashes during uniquing, lookup, printing, or pass execution. Diagnostic wording is also part of this test's expected signal.

## Test and Build Signals
Passing `VerifierTest.CrossContext*` tests confirms wrong-context IR is rejected with targeted diagnostics.
