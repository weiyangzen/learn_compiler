# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/invoke-argument-attributes.ll

## Purpose

Tests import of argument attributes on `invoke` instructions, especially preserving parameter attributes across exceptional control flow.

## Important APIs and Data Structures

Uses `invoke` to `@somefunc`, a personality function, landingpad/catch calls, and argument attributes such as pointer qualifiers on invoke operands. The expected MLIR structures are LLVM dialect invoke/call-region terminators with argument attributes.

## Control Flow

The function executes an `invoke`; the normal edge returns and the exceptional edge enters a landingpad with catch cleanup calls. The importer must attach argument attributes while also materializing the unwind destination.

## Dependencies

Depends on LLVM exception IR parsing, MLIR LLVM dialect exception constructs, `mlir-translate -import-llvm`, and FileCheck.

## Integration Points

Covers the LLVMIR import boundary for C++ exception-style CFG where calls have parameter attributes. This feeds correctness for imported code that later undergoes LLVM dialect transformations.

## Risks

Attributes can be dropped when invoke operands are handled separately from ordinary call operands. Exceptional blocks also risk malformed block arguments or personality metadata if import code changes.

## Test and Build Signals

Runs `mlir-translate -import-llvm %s | FileCheck %s`; the CHECK lines confirm the imported invoke retains the expected argument attribute form.
