# Research: sources/llvm-project/mlir/lib/ExecutionEngine/JitRunner.cpp

## Purpose
This file implements the shared CPU JIT runner entry point used by MLIR command-line execution tools. It parses input MLIR, applies optional MLIR and LLVM transformations, configures target machine options, creates an `ExecutionEngine`, invokes the selected entry function, prints supported return values, and reports errors.

## Important APIs/data structures
- `Options` owns command-line options for input file, entry point, result type, optimization level, target attributes, architecture, shared libraries, object dumping, JIT support probing, and implicit module parsing.
- `CompileAndExecuteConfig` carries an LLVM transformer, custom LLVM module builder, and runtime symbol map hook.
- `parseMLIRInput`, `getCommandLineOptLevel`, `compileAndExecute`, `compileAndExecuteVoidFunction`, `checkCompatibleReturnType`, and `compileAndExecuteSingleReturnFunction` implement the runner pipeline.
- `mlir::JitRunnerMain` is the exported entry point for tools.

## Control Flow
`JitRunnerMain` constructs options before parsing command-line flags. If `--host-supports-jit` is set, it attempts to create an LLJIT and prints `true` or `false`. Otherwise it builds an `MLIRContext`, parses the input file with optional implicit module insertion, verifies the top-level op is a symbol table, and runs an optional MLIR transformer. It detects the host target, applies `-mattr` and `-march`, creates a target machine, optionally builds an optimizing LLVM transformer from `-O0` through `-O3`, and dispatches by `entry-point-result`.

Void and single-return helpers verify that the entry function exists, is not external, has no parameters, and has the requested return type. `compileAndExecute` creates the execution engine, initializes it, looks up the packed function, optionally dumps the object file, and invokes the function via the packed `void **` ABI. Single-return helpers pass a pointer to stack storage and print the result.

## Dependencies
The file depends on MLIR parser, parse utilities, LLVM dialect, execution engine, optimization utilities, command-line parsing, ORC target machine builder, LLVM target features, and file utilities.

## Integration Points
Standalone runner tools call `JitRunnerMain` with a dialect registry and `JitRunnerConfig`. The runner integrates with `ExecutionEngine.cpp` for JIT creation/invocation and with caller-supplied MLIR/LLVM module transformations for tool-specific lowering pipelines. `--shared-libs` connects runtime support libraries to JIT execution.

## Risks
Only `void`, `i32`, `i64`, and `f32` entry-point result types are supported, and entry functions cannot take arguments. `compileAndExecuteConfig.runtimeSymbolMap` is populated but not used by `compileAndExecute`, so runtime symbol registration depends on execution-engine options and shared libraries. Command-line optimization flag parsing picks the first of `O0`..`O3` that is set. Unsupported result type dispatch yields a runtime error rather than compile-time validation.

## Test/build signals
Build coverage is the `MLIRJitRunner` target. Tests should cover parsing with and without implicit module insertion, each supported return type, missing/external/argument-taking entry points, `--host-supports-jit`, optimization levels, target attributes/architecture, shared library loading, object dumping, and error reporting.
