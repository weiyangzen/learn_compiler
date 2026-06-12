# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IR/Utils.cpp

## Purpose
This file provides Transform dialect utility functions for call graph validation and symbol-table merging. It supports transform libraries made of named sequences by rejecting recursion and safely merging symbols from another symbol table operation into a target symbol table operation.

## Important APIs/data structures
- `verifyNoRecursionInCallGraph(Operation *root)` builds an MLIR `CallGraph` and rejects recursive strongly connected components and external call graph nodes.
- `mergeSymbolsInto(Operation *target, OwningOpRef<Operation *> other)` merges symbols from another symbol-table op into `target`.
- Local helpers `canMergeInto` and `mergeInto` support merging compatible function-like external declarations into definitions or declarations.
- `SymbolTable`, `SymbolOpInterface`, `FunctionOpInterface`, `CallOpInterface`, `CallableOpInterface`, and `InlinerInterface` are the key MLIR abstractions.
- Transform dialect argument attributes `consumed` and `readonly` are preserved or checked while merging function declarations.

## Control flow
- Symbol merging first scans both symbol tables for collisions.
- Private symbols are renamed with `SymbolTable::renameToUnique` when a collision can be resolved by renaming.
- Public collisions are allowed only for compatible function-like symbols that can be merged; otherwise a diagnostic reports a doubly defined symbol.
- All source symbols are moved into the target region, and colliding function declarations are merged into the selected surviving function.
- After movement, call/callable ops are pre-verified, inliner legality is checked for calls to moved symbols, and the resulting call graph is checked for recursion.

## Dependencies
- Transform dialect utilities and dialect header.
- MLIR call graph analysis, verifier, call/function interfaces, and inlining utilities.
- LLVM SCC iterator and debug logging support.

## Integration points
- Used by transform library loading or preloading code that needs to combine named sequence modules without breaking symbol-table invariants.
- Enforces the same no-recursion rule expected by `transform.named_sequence` callables.
- Coordinates with Transform dialect consumption attributes to keep external declarations compatible with definitions.

## Risks
- Merging mutates both symbol names and symbol locations; incorrect symbol-table synchronization can leave stale lookups or broken call references.
- Function merging requires exact function type and compatible argument consumption annotations.
- The post-merge inliner legality check only focuses on moved symbols, so correctness relies on source modules already being verified.
- Recursive named sequences and unresolved external call graph nodes are hard failures.

## Test/build signals
- Build signal is compilation of the Transform dialect IR utility library.
- Tests should cover private symbol renaming, public duplicate errors, external declaration merging, mismatched signatures or consume annotations, illegal merged calls, and recursive named sequence detection.
