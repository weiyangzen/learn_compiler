# Research: sources/llvm-project/mlir/lib/Transforms/SymbolDCE.cpp

## Purpose

`SymbolDCE.cpp` implements dead-code elimination for symbol operations. It computes which symbols are reachable from non-discardable roots and symbol uses, then erases discardable symbols that are not live.

## Important APIs/Data Structures

- `impl::SymbolDCEPassBase<SymbolDCE>` provides the pass and the `numDCE` statistic.
- `SymbolTableCollection` resolves `SymbolRefAttr` uses within parent symbol tables.
- `DenseSet<Operation *> liveSymbols` records live symbol operations globally across nested symbol tables.
- A `SmallVector<Operation *, 16>` worklist propagates liveness from roots to referenced symbols.
- `SymbolOpInterface` supplies visibility and discardability checks.

## Control Flow

`runOnOperation()` first verifies that the target operation has the `SymbolTable` trait. It decides whether the top-level table is hidden from parents, computes liveness, and then walks nested symbol tables erasing symbol operations not found in `liveSymbols`.

`computeLiveness()` seeds the worklist with non-symbol operations and symbols that cannot be discarded. Symbols are discardable only if their table is hidden or the symbol is private and `canDiscardOnUseEmpty()` returns true. The worklist recursively handles nested symbol tables, scans non-symbol table regions conservatively, collects symbol uses, resolves them relative to the parent symbol table, and marks resolved symbols live.

## Dependencies

The file depends on MLIR symbol table APIs, operation walking, generated pass declarations, and LLVM debug logging/interleaving utilities. It does not run a general dataflow solver.

## Integration Points

The pass requires the scheduled operation to define a symbol table. It respects symbol visibility and `canDiscardOnUseEmpty()` contracts, and it uses `SymbolTableCollection::lookupSymbolIn()` for nested symbol references. It complements other DCE passes by targeting symbol reachability rather than SSA use-def liveness.

## Risks

If `SymbolTable::getSymbolUses()` returns no use range because an operation may contain unknown symbol tables, the pass emits an error and fails rather than deleting conservatively. Non-symbol operations are treated as live roots, so side-effecting or externally relevant code can keep referenced symbols alive. References to unknown symbols are ignored, which avoids failure but can hide malformed IR from this pass.

## Test/Build Signals

Tests should cover private discardable symbols being erased, public or non-discardable symbols remaining live, nested symbol tables with hidden/public visibility combinations, unknown symbol uses causing pass failure, and `numDCE` increments. Build signals include generated pass definitions and symbol table interface availability.
