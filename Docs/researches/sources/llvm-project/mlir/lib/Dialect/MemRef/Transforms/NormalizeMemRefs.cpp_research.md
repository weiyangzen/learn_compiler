# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/NormalizeMemRefs.cpp

## Purpose
This file implements an interprocedural pass that normalizes memref layout maps to identity layouts. It rewrites alloc-like values, reinterpret casts, function arguments, operation results, calls, and function signatures when all relevant uses are normalizable.

## Important APIs/data structures
The pass class is `NormalizeMemRefs`, generated from `GEN_PASS_DEF_NORMALIZEMEMREFSPASS`. Key methods include `runOnOperation`, `areMemRefsNormalizable`, `setCalleesAndCallersNonNormalizable`, `normalizeFuncOpMemRefs`, `updateFunctionSignature`, and `createOpResultsNormalized`. It uses `func::FuncOp`, `func::CallOp`, `func::ReturnOp`, MemRef ops, `normalizeMemRef`, `normalizeMemRefType`, and `replaceAllMemRefUsesWith`.

## Control Flow
The pass initializes a set of all functions in the module, removes functions with non-normalizable memref uses, and recursively removes callers and callees of non-normalizable functions. For each remaining function, it normalizes local alloc/alloca/reinterpret-cast operations, rewrites function arguments by inserting temporary normalized arguments and replacing uses, recreates normalizable result-producing operations with normalized memref result types, updates external function signatures, and recursively updates call sites and caller function signatures when return types change.

## Dependencies
The file depends on Affine utilities for memref use replacement, Func dialect operations, MemRef IR, MemRef pass definitions, and LLVM debug support. It assumes normalizable operations advertise `OpTrait::MemRefsNormalizable`.

## Integration Points
The pass operates at `ModuleOp` scope and coordinates function bodies with symbol uses. It is a pre-lowering cleanup that converts affine layout maps into explicit index remapping where possible, simplifying later lowering stages that prefer identity-layout memrefs.

## Risks
The analysis is conservative: a non-normalizable function causes its callers and callees to be removed from the normalization set. Symbol uses that are not calls are skipped in call-site rewriting. Multiple layout maps are not supported in result-use replacement. Region-moving during result normalization must preserve operation semantics.

## Test/build signals
Tests should cover argument normalization, alloc/alloca normalization, call result normalization, external function signature changes, return type propagation, non-normalizable use rejection, and recursive caller/callee exclusion. Build signals require Func, Affine utility, and MemRef transform support.
