# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/intrinsic.ll

## Purpose

This LLVM IR regression test exercises MLIR LLVMIR import coverage for a wide set of LLVM intrinsics, including math, bit manipulation, overflow, vector, constrained floating-point, memory, debug/trap, and experimental intrinsics. It verifies that `mlir-translate -import-llvm` maps intrinsic calls into the expected LLVM dialect operations and attributes.

## Important APIs and Data Structures

The important inputs are LLVM intrinsic declarations and calls such as `llvm.fmuladd`, `llvm.is.fpclass`, exponential/log/trig intrinsics, bitreverse/bswap/ctlz/cttz/ctpop, overflow intrinsics, vector reduce intrinsics, `llvm.assume`, lifetime/invariant intrinsics, constrained FP intrinsics, and memory intrinsics. The expected data structures are MLIR LLVM dialect ops, intrinsic attributes, vector/scalar types, and result structs for multi-result intrinsics.

## Control Flow

Each test function calls one intrinsic family, and FileCheck labels isolate the corresponding imported `llvm.func`. The importer parses the module, resolves intrinsic IDs from declarations, converts calls to dialect operations or preserved LLVM call forms, and emits MLIR checked by `CHECK` lines.

## Dependencies

Depends on the LLVM IR parser, MLIR LLVMIR import path in `mlir-translate`, LLVM intrinsic name/type resolution, and FileCheck. It is self-contained IR with no runtime dependency.

## Integration Points

Integrated in the MLIR Target/LLVMIR import test suite as broad intrinsic compatibility coverage. It protects importer behavior used by downstream dialect conversion and round-trip workflows that expect LLVM intrinsic semantics to survive import.

## Risks

High risk comes from intrinsic signature churn, overloaded intrinsic suffix handling, constrained FP attribute translation, vector result typing, and cases where an intrinsic should become a first-class MLIR op rather than a generic call. The large file also makes accidental CHECK weakening easy.

## Test and Build Signals

The direct signal is `mlir-translate -import-llvm %s | FileCheck %s`. Passing means all checked intrinsic imports produce stable MLIR syntax and attributes.
