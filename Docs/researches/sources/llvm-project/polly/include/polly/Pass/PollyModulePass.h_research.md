# Research: sources/llvm-project/polly/include/polly/Pass/PollyModulePass.h

## Purpose

`PollyModulePass.h` declares a new-pass-manager module-level adapter for running Polly. It is optional, allowing pipeline configuration to skip it when disabled.

## Important APIs and Data Structures

- `class PollyModulePass : public llvm::OptionalPassInfoMixin<PollyModulePass>` is the module pass wrapper.
- `llvm::PreservedAnalyses run(llvm::Module &M, llvm::ModuleAnalysisManager &)` is the module pass entry point.

## Control Flow

The module pass manager invokes `run` once for a module. The implementation is expected to iterate or configure function-level Polly work through module analyses/proxies and then return preservation information for the module pipeline.

## Dependencies

The header includes `llvm/IR/PassManager.h`, which supplies `Module`, `ModuleAnalysisManager`, `PreservedAnalyses`, and `OptionalPassInfoMixin`.

## Integration Points

This pass participates in registration through `RegisterPasses.h` and is a bridge between module-level LLVM pipelines and Polly's function/SCoP processing.

## Risks

Module/function analysis proxy handling is delicate in the new pass manager. Incorrect preservation can stale analyses across functions. Optional-pass semantics must align with command-line and plugin registration behavior.

## Test and Build Signals

Tests should ensure the module pass is registerable, can run in a module pipeline, and handles modules with no profitable functions. Build failures would usually reflect LLVM pass-manager API changes.
