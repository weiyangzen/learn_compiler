# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Transforms/Passes.h

## Purpose
Declares the public pass registration and generated pass declaration surface for Func transforms.

## Important APIs/Data Structures
The file includes builtin ops and pass support, then includes generated declarations and registration from `Passes.h.inc` using `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION`.

## Control Flow
No pass body is local; users include this header to create/register Func passes defined in `Passes.td`.

## Dependencies
Depends on `mlir/IR/BuiltinOps.h`, `mlir/Pass/Pass.h`, and generated Func pass includes.

## Integration Points
Integrated by Func transform implementations, tools, and pass pipeline registration.

## Risks
Macro ordering must match MLIR pass generation conventions. Any pass added to `Passes.td` must be regenerated and implemented.

## Test/Build Signals
Build signals include successful generation of `Passes.h.inc` and compilation of pass registration. Pipeline parsing for Func passes validates registration.
