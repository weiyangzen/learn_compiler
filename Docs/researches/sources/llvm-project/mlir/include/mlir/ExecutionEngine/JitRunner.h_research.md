# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/JitRunner.h

## Purpose

`JitRunner.h` declares a shared command-line driver entry point for tools that parse MLIR, transform it, lower it to LLVM IR, JIT compile it, and execute it on the CPU.

## Important APIs and Data Structures

`JitRunnerOptions` stores the main function name and type requested by command-line options. `JitRunnerConfig` allows clients to provide an MLIR transformer, a custom LLVM module builder, and a runtime symbol map callback. `JitRunnerMain` is the public driver entry point.

## Control Flow

Tools call `JitRunnerMain(argc, argv, registry, config)`. The runner parses input using the provided dialect registry, applies the optional MLIR transformer, builds LLVM IR through either the default or custom builder, registers runtime symbols, creates an `ExecutionEngine`, and invokes the configured entry point.

## Dependencies

It depends on LLVM function refs, ORC symbol maps, MLIR dialect registry, MLIR operation, LLVM module/context forward declarations, and the execution-engine implementation.

## Integration Points

This header is used by MLIR CPU runner binaries that want consistent command-line behavior while customizing dialects, lowering pipelines, or runtime symbol registration.

## Risks

The registry must contain all dialects used by input IR. Transformer and module-builder callbacks must agree on expected lowering stage. The main function name/type options must match the emitted callable wrapper.

## Test/Build Signals

Signals include runner tools compiling against the header, command-line execution tests, custom transformer tests, custom symbol registration tests, and failure diagnostics for missing dialects or unresolved entry points.
