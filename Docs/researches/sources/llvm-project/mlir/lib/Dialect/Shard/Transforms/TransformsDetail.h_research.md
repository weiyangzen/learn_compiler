# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/TransformsDetail.h

## Purpose
This header defines a small shared pattern base for Shard transform implementations that need access to a `SymbolTableCollection`.

## Important APIs/data structures
`OpRewritePatternWithSymbolTableCollection<Op>` derives from `OpRewritePattern<Op>` and stores a protected reference to `SymbolTableCollection`. Its templated constructor forwards ordinary rewrite-pattern arguments to the base class while capturing the symbol table collection.

## Control Flow
There is no runtime control flow beyond construction. Pattern classes such as `GridShapeFolder`, `ProcessMultiIndexOpLowering`, and `AllSliceOpLowering` inherit from this base so their `matchAndRewrite` methods can resolve grid symbols efficiently.

## Dependencies
The header depends on `mlir/IR/PatternMatch.h` and `mlir/IR/SymbolTable.h`.

## Integration Points
Shard transform source files include this header when patterns need symbol lookup and caching. It keeps constructor signatures consistent for adding patterns with `patterns.add<Pattern>(symbolTableCollection, context)`.

## Risks
The symbol table collection is stored by reference, so callers must keep it alive for the lifetime of the rewrite pattern set. If the IR mutates symbol tables in ways the collection does not observe, cached lookups may become stale.

## Test/build signals
Build tests should compile all Shard transform files that instantiate this template. Behavioral tests are indirect through patterns that use symbol lookup, such as grid shape folding and op lowerings.
