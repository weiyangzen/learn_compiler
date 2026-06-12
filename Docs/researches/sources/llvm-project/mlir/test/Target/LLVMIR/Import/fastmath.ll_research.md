# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/fastmath.ll

## Purpose
This test verifies import of LLVM fast-math flags on floating-point operations and calls.

## Important APIs/Data Structures
It covers flags such as `fast`, `nnan`, `ninf`, `nsz`, `arcp`, `contract`, `afn`, and `reassoc` on arithmetic, comparisons, selects, and call-like operations where applicable.

## Control Flow
The functions are mostly straight-line floating-point computations so FileCheck can focus on imported `fastmathFlags` or equivalent MLIR attributes.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and LLVM dialect support for fast-math flag attributes.

## Integration Points
Fast-math flags preserve optimization and numerical-contract assumptions across LLVM-to-MLIR translation.

## Risks
Losing flags can reduce optimization; adding or combining flags incorrectly can change floating-point semantics. Different operation categories may support different subsets, so mapping must be precise.

## Test/Build Signals
FileCheck validates that each flagged LLVM operation imports with the expected fast-math attribute set.
