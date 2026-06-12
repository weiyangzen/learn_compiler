# Research: sources/llvm-project/polly/include/polly/Support/DumpModulePass.h

## Purpose

`Support/DumpModulePass.h` declares a required module pass that dumps the whole LLVM module to a named file. It is a debugging/support utility for capturing module IR during a pass pipeline.

## Important APIs and Data Structures

- `struct DumpModulePass final : llvm::RequiredPassInfoMixin<DumpModulePass>` is the pass wrapper.
- It stores `std::string Filename` and `bool IsSuffix`.
- Constructors support either a filename or a suffix-based naming mode.
- `llvm::PreservedAnalyses run(llvm::Module &M, llvm::ModuleAnalysisManager &AM)` is the module pass entry point.

## Control Flow

When run, the pass derives an output filename either directly or from a suffix, dumps the module, and reports preserved analyses. It should be observational, not transformational.

## Dependencies

The header includes `llvm/IR/PassManager.h` and `<string>`, using LLVM module pass infrastructure.

## Integration Points

This utility can be inserted around Polly registration or module/function pass boundaries to inspect generated or transformed IR. It pairs with `DumpFunctionPass` for narrower dumps.

## Risks

Filename derivation and overwrite behavior are practical risks in test and developer workflows. Since it is a required pass, it must behave predictably in pipelines where optional passes are skipped. Preservation must stay accurate.

## Test and Build Signals

Tests should validate direct filename and suffix modes and ensure dumped IR matches the input module when no other pass mutates it. Build failures would reflect LLVM pass-manager API drift.
