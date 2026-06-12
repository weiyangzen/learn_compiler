# Research: sources/llvm-project/polly/lib/CodeGen/IRBuilder.cpp

## Purpose

`IRBuilder.cpp` implements Polly-specific IRBuilder annotation support. It provides `ScopAnnotator`, which attaches loop metadata for parallel/vector behavior and memory metadata for alias scopes/noalias information to instructions emitted during Polly code generation.

The file is a metadata layer rather than a code-shape generator. It helps generated Polly IR communicate dependence and aliasing facts to LLVM's later optimization passes.

## Important APIs and Data Structures

- `ScopAnnotator` tracks active generated loops, parallel access groups, alias scope metadata, and staged loop-band attributes.
- `buildAliasScopes(Scop &S)` constructs alias scope and noalias metadata for SCoP arrays when the number of arrays is below `MaxArraysInAliasScops`.
- `pushLoop(Loop *L, bool IsParallel)` and `popLoop(bool IsParallel)` maintain loop nesting and parallel access-group stacks during code generation.
- `annotateLoopLatch(CondBrInst *, bool, std::optional<bool>)` attaches `llvm.loop` metadata, including user-provided band metadata, `llvm.loop.parallel_accesses`, and optional `llvm.loop.vectorize.enable`.
- `annotate(Instruction *)` attaches `MD_access_group`, `alias.scope`, and `noalias` metadata to memory operations when applicable.
- Helper functions `getID()`, `addVectorizeMetadata()`, `addParallelMetadata()`, `getMemAccInstPointerOperand()`, and `findBasePtr()` construct metadata and identify memory base pointers.

## Control Flow

Before codegen emits memory instructions, `CodeGeneration.cpp` creates a `ScopAnnotator` and calls `buildAliasScopes()` after new arrays have been allocated. `buildAliasScopes()` filters SCoP arrays to real array-kind storage, skips alias metadata if too many arrays are present, creates one alias scope per base pointer, and creates a noalias list containing all other array scopes for each array.

As loop nodes are generated, the node builder pushes loop context. For parallel loops, `pushLoop()` creates a distinct access group and records it. On loop exit, `popLoop()` removes the active loop and access group and checks loop-attribute stack balance.

When a loop latch branch is available, `annotateLoopLatch()` builds or extends a self-referential `llvm.loop` metadata node. It preserves active band metadata where possible, then appends parallel and vectorization metadata as requested.

For each generated instruction, `annotate()` first ignores non-memory instructions. For memory instructions, it attaches access-group metadata for active parallel loops. If alias scopes were built and the instruction has a single identifiable pointer operand, it finds the base pointer through GEP/bitcast operators, resolves any alternative alias base, and adds `alias.scope` and `noalias` metadata.

## Dependencies

The file depends on `polly/CodeGen/IRBuilder.h` for class declarations and on `ScopInfo.h` for array metadata. It also uses `ScopHelper.h` for `MemAccInst`.

LLVM dependencies include `Metadata`, `MDNode`, `MDString`, `ValueAsMetadata`, `ConstantInt`, `GEPOperator`, `BitCastOperator`, memory instructions, and loop branch metadata conventions.

The annotator relies on `ScalarEvolution` mainly for context and as an initialization signal from `buildAliasScopes()`.

## Integration Points

`PollyIRBuilder` uses `IRInserter(Annotator)` so generated instructions can be annotated as they are inserted. `CodeGeneration.cpp` owns annotator setup. `IslNodeBuilder` and loop generators coordinate push/pop loop calls and latch annotation.

Alias scope construction depends on `ScopArrayInfo` base pointers from `ScopInfo.cpp` and any newly allocated arrays from `IslNodeBuilder`.

Loop metadata integrates with LLVM's vectorizer and parallel-access metadata consumers. Memory alias metadata integrates with alias analysis and later memory optimizations.

## Risks

Alias scope construction is intentionally skipped above `MaxArraysInAliasScops` because it is quadratic in the number of arrays and can increase compile time and code size. Raising or bypassing the threshold can hurt large SCoPs.

Base-pointer discovery is local and simpler than `ScalarEvolution::getPointerBase` because IR is under construction. New pointer-producing operations may not be recognized, causing missed metadata rather than incorrect metadata in most cases.

Incorrect alias metadata is dangerous. If two pointers can alias but are placed in mutually noalias scopes, later LLVM optimizations may miscompile. The metadata must stay aligned with Polly's alias assumptions.

Loop stack balance is enforced by assertions. Missing `popLoop()` or leaked staging attributes can break debug builds and also attach metadata to the wrong instructions.

The file skips call instructions other than memset-like memory intrinsics for alias metadata because multi-pointer calls are ambiguous. Extending that support requires per-argument metadata design.

## Test and Build Signals

This file is compiled into `Polly` through `polly/lib/CMakeLists.txt`.

Relevant tests check generated `llvm.loop.parallel_accesses`, `llvm.loop.vectorize.enable`, `MD_access_group`, `alias.scope`, and `noalias` metadata in Polly codegen output.

Failure signals include missing expected metadata, verifier complaints about malformed self-referential loop metadata, assertion failures for loop stack imbalance, or downstream optimization misbehavior caused by over-aggressive alias annotations.
