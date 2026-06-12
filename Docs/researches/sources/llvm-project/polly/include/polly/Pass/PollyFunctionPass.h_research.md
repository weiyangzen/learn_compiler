# Research: sources/llvm-project/polly/include/polly/Pass/PollyFunctionPass.h

## Purpose

`PollyFunctionPass.h` declares the new-pass-manager function pass that runs Polly's phase manager on a single LLVM function.

## Important APIs and Data Structures

- `class PollyFunctionPass : public llvm::PassInfoMixin<PollyFunctionPass>` is the pass wrapper.
- `llvm::PreservedAnalyses run(llvm::Function &F, llvm::FunctionAnalysisManager &)` is the new pass-manager entry point.

## Control Flow

LLVM's function pass manager invokes `run` for each function. The implementation constructs or obtains Polly pass options and delegates to `runPollyPass` from `PhaseManager.h`, then reports preserved analyses depending on whether Polly changed the function.

## Dependencies

The header includes `llvm/IR/PassManager.h` and depends on LLVM `Function` and `FunctionAnalysisManager` types through that include.

## Integration Points

This is one of the concrete pass-manager adapters for the phase manager. It is registered through Polly pass registration infrastructure and connects LLVM's function pipeline to SCoP detection and transformation.

## Risks

Preserved-analysis reporting must match actual mutation. If the pass changes IR but preserves too much, downstream passes can see stale analyses. If it preserves too little, compile time may degrade. Option consistency failures must be surfaced in a way compatible with pass-manager execution.

## Test and Build Signals

Build tests catch pass-manager signature drift. Pipeline tests should confirm the pass can be parsed/registered and that analysis preservation is sane for functions with and without SCoPs.
