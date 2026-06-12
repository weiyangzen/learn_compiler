# Research: sources/llvm-project/polly/include/polly/CodeGen/IslAst.h

## Purpose
Declares Polly's interface for creating and querying ISL ASTs from SCoPs and dependence information.

## Important APIs/data structures
Defines move-only `IslAst`, `IslAstInfo`, and `IslAstInfo::IslAstUserPayload`. Payload fields record loop parallelism, innermost/outermost status, reduction parallelism, minimal dependence distance, build context, and broken reductions.

## Control flow
`IslAst::create` builds an AST from a `Scop` and dependences, stores a root node and run condition, and exposes copies of AST/run-condition objects. `IslAstInfo` wraps the AST and offers static helpers to retrieve node payload, schedule, dependence distance, broken reductions, and build context from ISL nodes.

## Dependencies
Depends on Polly `DependenceInfo`, `Scop`, `MemoryAccess`, ISL C++ wrappers and context, LLVM `SmallPtrSet`, and `raw_ostream`.

## Integration points
Feeds `IslNodeBuilder` and top-level code generation with schedule-tree-derived AST nodes and per-node metadata.

## Risks
ISL node payload ownership/lifetime must remain valid while code generation queries nodes. Parallelism flags affect OpenMP/vectorization decisions.

## Test/build signals
Validated by AST generation tests, codegen tests that inspect loop structure, and dependency-sensitive parallelism tests.
