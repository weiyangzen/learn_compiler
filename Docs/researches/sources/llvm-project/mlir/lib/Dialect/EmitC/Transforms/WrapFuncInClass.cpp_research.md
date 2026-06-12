# Research: sources/llvm-project/mlir/lib/Dialect/EmitC/Transforms/WrapFuncInClass.cpp

## Purpose
This file implements an EmitC pass/pattern that wraps an `emitc.func` into an `emitc.class`, converts function arguments into class fields, and creates a member-like function body that reads those fields.

## Important APIs/data structures
`WrapFuncInClassPass` derives from generated `WrapFuncInClassPassBase`. `WrapFuncInClass` is an `OpRewritePattern<emitc::FuncOp>`. Public population API is `emitc::populateWrapFuncInClass`. The pattern creates `ClassOp`, `FieldOp`, `FuncOp`, and `GetFieldOp`.

## Control flow
The pass populates the pattern set with the configured `funcName` and applies it using `walkAndApplyPatterns`. The pattern creates a class named from the original function symbol plus `Class`, creates one field per original argument with generated names `fieldNameN`, transfers argument discardable attributes to fields, creates a new function inside the class with the configured name and original function type, moves the old function body into it, inserts `get_field` ops at the start, replaces uses of original function arguments with field reads, erases all function arguments, and replaces the original function with the class op.

## Dependencies
The file depends on EmitC IR, EmitC pass/transform declarations, MLIR attributes/builders, pattern rewriting, and the walk pattern rewrite driver.

## Integration points
This is an EmitC transform pass used to restructure standalone functions into class-contained code, likely for C++ emission patterns that need state captured as fields.

## Risks
Generated field names are simple positional strings and may collide with existing symbols if the target class body is extended. The new function initially uses the old function type before arguments are erased, so correctness depends on `eraseArguments` updating the signature. The pattern assumes all arguments can become fields and does not special-case unsupported field types beyond downstream `FieldOp` verification.

## Test/build signals
The file builds into `MLIREmitCTransforms`. Tests should check argument-to-field conversion, attribute transfer, body movement, argument erasure, configured member function name, and verifier behavior for unsupported argument/field types.
