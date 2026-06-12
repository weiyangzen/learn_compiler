# Research: sources/llvm-project/polly/include/polly/ScopInliner.h

## Purpose

`ScopInliner.h` declares a CGSCC pass that can inline functions in support of Polly SCoP processing. It operates over LLVM's lazy call graph rather than directly over a `Scop`.

## Important APIs and Data Structures

- `class ScopInlinerPass : public llvm::OptionalPassInfoMixin<ScopInlinerPass>` is the pass wrapper.
- It stores an `llvm::IntrusiveRefCntPtr<llvm::vfs::FileSystem> FS`, allowing file-system-aware behavior.
- `llvm::PreservedAnalyses run(llvm::LazyCallGraph::SCC &C, llvm::CGSCCAnalysisManager &AM, llvm::LazyCallGraph &CG, llvm::CGSCCUpdateResult &UR)` is the CGSCC entry point.

## Control Flow

LLVM's CGSCC pass manager invokes `run` on strongly connected components of the lazy call graph. The pass can transform calls and update the call graph through `CGSCCUpdateResult`, then report preserved analyses.

## Dependencies

The header includes LLVM CGSCC pass-manager and virtual-file-system support. It forward-declares `llvm::vfs::FileSystem`.

## Integration Points

Inlining can expose larger affine regions to `ScopDetection` by removing call boundaries. It must run in a pipeline position where modified functions are later analyzed by Polly's function passes.

## Risks

Call graph updates and analysis preservation are delicate in CGSCC passes. Inlining can increase compile time or code size and can change which functions become valid SCoPs. Virtual file system handling must be initialized consistently for any inline-decision support that reads files.

## Test and Build Signals

Tests should verify pipeline registration and that inlining exposes expected SCoP opportunities without corrupting the lazy call graph. Build failures would follow LLVM CGSCC API changes.
