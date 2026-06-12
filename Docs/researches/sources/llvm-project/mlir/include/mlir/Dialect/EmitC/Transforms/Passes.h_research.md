# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/Transforms/Passes.h

## Purpose
Declares the public pass registration surface for EmitC transforms.

## Important APIs/Data Structures
The file includes MLIR pass support and generated EmitC pass declarations/registration through `Passes.h.inc` using `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION`.

## Control Flow
No pass bodies are implemented here. Users include this header to create or register EmitC passes generated from `Passes.td`.

## Dependencies
Depends on `mlir/Pass/Pass.h` and generated pass include fragments.

## Integration Points
Integrated by EmitC transform implementation files, pass pipelines, tools, and dialect conversion setups.

## Risks
Generated include availability and macro ordering are the main risks. Pass declarations must stay synchronized with `Passes.td`.

## Test/Build Signals
Build signals include generated `Passes.h.inc` and successful pass registration compilation. Pipeline tests should find `form-expressions` and `wrap-emitc-func-in-class`.
