# Research: sources/llvm-project/mlir/lib/Pass/PassCrashRecovery.cpp

## Purpose
This file implements crash and failure reproducer generation for MLIR pass pipelines, including global and localized reproducers stored as MLIR resources.

## Important APIs/data structures
Key types are `detail::RecoveryReproducerContext`, `detail::PassCrashReproducerGenerator`, `CrashReproducerInstrumentation`, `FileReproducerStream`, `ReproducerStreamFactory`, `PassReproducerOptions`, and `PassManager` crash-recovery methods. Reproducer resources include `pipeline`, `disable_threading`, and `verify_each`.

## Control Flow
`RecoveryReproducerContext` clones pre-crash IR, registers itself globally, and generates a reproducer on signal or failure. `PassCrashReproducerGenerator` initializes a global context for full-pipeline reproducers or creates per-pass contexts for local reproducers. Instrumentation records running passes before/after pass execution and finalizes on failures. `PassManager::runWithCrashRecovery` wraps `runPasses` in `llvm::CrashRecoveryContext`, using a safe thread when threading is enabled. Reproducer options parse resources and can replace a pass manager pipeline, disable threading, and set verifier behavior.

## Dependencies
The file depends on `PassDetail.h`, MLIR diagnostics, symbol tables, verifier, parser, pass APIs, file utilities, LLVM crash recovery, managed statics, mutexes, signals, threading, and `ToolOutputFile`.

## Integration Points
`PassManager::enableCrashReproducerGeneration` installs the instrumentation. `makeReproducer` offers direct reproducer creation. Parser integration occurs through `PassReproducerOptions::attachResourceParser`, allowing a saved reproducer file to reconstruct pipeline options.

## Risks
Local reproducers require multithreading to be disabled. Signal handling operates over a global set of active contexts and may generate multiple reproducers when several pass managers are active. Reproducers clone the operation before execution, so memory cost scales with IR size. Dynamic pipelines require disabling and re-enabling parent contexts to avoid misleading local reproducers.

## Test/build signals
Tests should cover failure reproducers, local/global modes, signal-style crash paths where practical, resource parsing, pipeline reapplication, verifier/threading flags, and diagnostics that name running passes. Build signals include linkage with parser, verifier, and LLVM crash recovery support.
