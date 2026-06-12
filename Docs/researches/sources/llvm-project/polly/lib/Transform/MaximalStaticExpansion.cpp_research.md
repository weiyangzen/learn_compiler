# Research: sources/llvm-project/polly/lib/Transform/MaximalStaticExpansion.cpp

## Purpose

`MaximalStaticExpansion.cpp` implements Polly's maximal static expansion transform. It creates expanded private arrays for eligible SCoP arrays or scalars so each dynamic statement instance writes to a distinct memory cell, then redirects dependent reads to the expanded storage. The goal is to remove dependences by replacing reused storage with expanded per-instance storage where the dependence information proves this is safe.

## Important APIs and Data Structures

- `polly::runMaximalStaticExpansion(Scop &S, DependenceAnalysis::Result &DI)`: exported pass utility.
- `MaximalStaticExpansionImpl`: local implementation class holding the current `Scop`, RAW dependence map, and `OptimizationRemarkEmitter`.
- `isExpandable`: eligibility gate for value, PHI, exit-PHI, and array `ScopArrayInfo` objects.
- `filterDependences`: extracts dependence maps relevant to a specific `MemoryAccess` and its `ScopArrayInfo`.
- `expandAccess`: creates a new expanded `ScopArrayInfo`, builds a domain-to-expanded-index access relation, marks the array heap allocated, and installs the new access relation.
- `mapAccess`: rewrites reads or writes using filtered dependence maps and the expanded array id.
- `expandPhi`: special handling for PHI storage, expanding the PHI read and remapping incoming writes.

## Control Flow

`runMaximalStaticExpansion` fetches reference-level RAW dependences, constructs the implementation object, and calls `expand`. The implementation snapshots the SCoP's current arrays so new arrays created during expansion are not immediately revisited.

For each `ScopArrayInfo`, `isExpandable` collects all write and read accesses and rejects unsupported cases. Value storage is accepted through `Scop::getValueDef` and `getValueUses`. PHI storage is accepted only when all reads are covered by incoming writes and would not read the original scalar. Exit PHIs are rejected. Array storage is accepted only with exactly one must-write, no may-writes, no same-statement read-after-write to the same element, and reads that have exactly one relevant dependence covering the statement domain.

Expansion then either expands the single write and remaps all dependent reads, or expands the PHI read and remaps PHI incoming writes. `expandAccess` sizes the new array from constant-bounded statement-domain dimensions and sets an identity-like relation from statement instance coordinates to expanded array coordinates.

## Dependencies

The implementation uses `DependenceInfo` for RAW maps, `ScopInfo` for `Scop`, `ScopStmt`, `MemoryAccess`, and `ScopArrayInfo`, `ISLTools` for constants and dimension utilities, and LLVM optimization remarks for explaining expansion rejections. It relies on ISL maps/sets for all eligibility and relation rewrites.

## Integration Points

`polly::runMaximalStaticExpansion` is the public integration point for the Polly transform pipeline. It mutates the `Scop` by creating new arrays with `Scop::createScopArrayInfo` and by calling `MemoryAccess::setNewAccessRelation`. The printed report controlled by `polly-print-mse` dumps the post-expansion array list and accesses.

The pass consumes dependence results but does not directly invalidate them in this file. Callers need to account for changed access relations if later analyses depend on original dependences.

## Risks

Expansion correctness relies on precise RAW dependences. The implementation rejects many ambiguous cases, including may-writes, exit PHIs, more than one array write, reads that may reach original storage, and multi-map dependences. Constant-bounded statement domains are asserted in debug builds for expanded sizes; nonconstant or unexpectedly large bounds would be unsafe for expansion.

There is a narrow implementation concern in `mapAccess`: when one access has no relevant dependence, the function returns immediately rather than continuing to later accesses. If a mixed set ever reaches this point, later accesses would not be processed.

## Test and Build Signals

Useful tests should exercise scalar value expansion, PHI expansion, array expansion with a single must-write, and rejection paths that emit optimization remarks. `-polly-print-mse` should show new `_expanded` arrays and updated access relations. Build signals are normal Polly/LLVM compilation with ISL C++ bindings and optimization remark support.
