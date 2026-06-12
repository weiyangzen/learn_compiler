# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandalonePasses.td

## Purpose
Declares the example standalone pass that renames `func.func @bar` to `@foo` and folds via greedy rewrite.

## Important APIs/Data Structures
`StandaloneSwitchBarFoo` pass with command-line name `standalone-switch-bar-foo` over `::mlir::ModuleOp`.

## Control Flow
Tablegen emits the pass base class and registration declarations; the implementation supplies rewrite behavior in C++.

## Dependencies
Depends on `mlir/Pass/PassBase.td`.

## Integration Points
Consumed by include CMake tablegen, implemented in `StandalonePasses.cpp`, registered by tools/plugins.

## Risks
Summary mentions folding but implementation only applies the rename pattern greedily; any additional folding depends on MLIR rewrite infrastructure behavior.

## Test/Build Signals
Generated pass header and `standalone-opt --standalone-switch-bar-foo` availability.
