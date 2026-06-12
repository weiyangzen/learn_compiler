# Research: sources/llvm-project/mlir/lib/ExecutionEngine/OptUtils.cpp

## Purpose
This file provides the MLIR execution engine helper that creates an LLVM module optimization transformer. The transformer is a callable used after MLIR-to-LLVM translation and before JIT/object emission to run LLVM's default optimization pipeline.

## Important APIs/data structures
The main API is `mlir::makeOptimizingTransformer(unsigned optLevel, unsigned sizeLevel, TargetMachine *targetMachine)`, returning `std::function<llvm::Error(llvm::Module *)>`. The local `mapToLevel` maps numeric optimization levels 0 through 3 to `llvm::OptimizationLevel::O0` through `O3`. The transformer constructs LLVM analysis managers, `PipelineTuningOptions`, `PassBuilder`, and a `ModulePassManager`.

## Control Flow
The returned lambda first validates the requested optimization level. It then initializes loop, function, CGSCC, and module analysis managers; enables loop unrolling, interleaving, loop vectorization, and SLP vectorization; registers analyses with `PassBuilder`; builds the per-module default pipeline for the mapped optimization level; and runs it on the module.

## Dependencies
The implementation depends on LLVM's new pass manager (`PassBuilder`, analysis managers, `ModulePassManager`), `llvm::OptimizationLevel`, `llvm::TargetMachine`, and `llvm::Error` utilities. It includes `mlir/ExecutionEngine/OptUtils.h` as the public declaration point.

## Integration Points
Execution-engine code can install this transformer into JIT setup so generated LLVM IR receives the same default LLVM optimization pipeline used by normal compiler flows. Passing a `TargetMachine` lets the pipeline register target-specific analysis and codegen cost information through LLVM's pass infrastructure.

## Risks
`sizeLevel` is accepted only for error reporting and is not mapped to `Os` or `Oz`, so callers expecting size optimization behavior will not get it. Numeric levels outside 0 through 3 return an `llvm::StringError` instead of running a pipeline. The hard-coded tuning options enable vectorization and unrolling even for all mapped optimization levels, so changes to LLVM defaults may not be fully reflected here.

## Test/build signals
Build signals come from compiling against the LLVM pass-manager APIs. Functional tests should verify that valid opt levels run without error, invalid levels return an error containing the requested optimization/size level, and generated execution-engine code still links and executes after the transformer is applied.
