# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/ODS/Context.h

## Purpose

`Context.h` declares the ODS metadata registry used by PDLL. It stores imported dialects, operations, attribute constraints, and type constraints.

## Important APIs and Data Structures

- `Context` owns `StringMap<std::unique_ptr<...>>` tables for attribute constraints, dialects, and type constraints.
- `insertAttributeConstraint` and `insertTypeConstraint` return canonical constraint references.
- `insertDialect` returns a canonical dialect object.
- `lookupDialect`, `getDialects`, `insertOperation`, `lookupOperation`, and `print` expose the registry.
- `insertOperation` reports both the operation pointer and whether insertion was new.

## Control Flow

ODS import populates constraints and dialects, then inserts operations under dialect-derived names. Parser and semantic passes query by dialect or fully qualified operation name. Printing emits the current registry for diagnostics or debugging.

## Dependencies

The header depends on MLIR support aliases, LLVM `STLExtras`, `SmallVector`, `StringMap`, `SMLoc`, and ODS classes declared in neighboring headers.

## Integration Points

It owns objects described by `Constraint.h`, `Dialect.h`, and `Operation.h`. PDLL AST operation types and parser completions use this context to resolve operation names and constraints.

## Risks

Pointer/reference stability depends on the owning context lifetime. Duplicate insertion must preserve existing objects. Operation names need consistent dialect extraction or `lookupOperation` will miss metadata. The include guard suffix appears inconsistent, so future edits should avoid duplicating that typo elsewhere.

## Test and Build Signals

Signals include registry unit tests for duplicate insertion and lookup, PDLL completion tests for dialect/operation names, and ODS import tests that verify printed registry content and source locations.
