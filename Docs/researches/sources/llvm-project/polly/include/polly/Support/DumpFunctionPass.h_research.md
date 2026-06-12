# Research: sources/llvm-project/polly/include/polly/Support/DumpFunctionPass.h

## Purpose

`Support/DumpFunctionPass.h` declares a required function pass that dumps a function to a file or named output form. It is a debugging/support pass for inspecting IR at points in a pipeline.

## Important APIs and Data Structures

- `struct DumpFunctionPass final : llvm::RequiredPassInfoMixin<DumpFunctionPass>` is the pass wrapper.
- It stores `std::string Suffix`.
- `DumpFunctionPass(std::string Suffix)` configures naming.
- `llvm::PreservedAnalyses run(llvm::Function &F, llvm::FunctionAnalysisManager &AM)` is the function pass entry point.

## Control Flow

When run on a function, the pass writes or emits that function using the configured suffix and reports preserved analyses. Because it is a dump pass, it should not mutate IR.

## Dependencies

The header includes `llvm/IR/PassManager.h` and `<string>`, using LLVM function pass infrastructure.

## Integration Points

This pass can be registered in debugging pipelines around Polly phases to capture function IR before or after transformations. It complements `DumpModulePass`.

## Risks

The main risks are output naming collisions and accidentally reporting preservation incorrectly if implementation mutates metadata or diagnostics. Required-pass behavior means it should run even under optimization-disabled contexts, so it must remain cheap and side-effect controlled.

## Test and Build Signals

Tests can check that the pass is pipeline-parseable and emits expected dump files or output names. Build signals include LLVM pass-manager signature changes.
