# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/incorrect-constexpr-inst-caching.ll

## Purpose
This regression test guards against incorrect caching of instructions emitted while lowering constant expressions.

## Important APIs/Data Structures
It uses two string globals and a struct array with GEP constant expressions that have different index operands. The file is marked `REQUIRES: asserts`, suggesting it protects an assertion-sensitive importer path.

## Control Flow
The initializer lowering emits operation chains for constants, GEPs, undef values, and insertvalue operations. No runtime function control flow is involved.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, assertions-enabled test configuration, and correct constant-expression instruction mapping.

## Integration Points
Constant-expression lowering often materializes instructions in MLIR global initializer regions. This test ensures those temporary instructions are not incorrectly shared between different constant expressions.

## Risks
Incorrect instruction-map reuse can cause wrong GEP indices or assertion failures. The risk is subtle because structurally similar expressions differ only in operands.

## Test/Build Signals
The RUN line passes only in asserts builds, and FileCheck expects distinct constants `0/1` and `2/3` feeding separate GEPs.
