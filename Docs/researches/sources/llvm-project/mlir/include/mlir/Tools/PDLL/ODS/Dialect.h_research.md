# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/ODS/Dialect.h

## Purpose

`Dialect.h` declares the PDLL ODS representation of a dialect and the operations associated with it.

## Important APIs and Data Structures

- `Dialect` stores a dialect `name`.
- `insertOperation` creates or returns an existing `Operation`.
- `lookupOperation` finds operations by name.
- `getOperations` exposes the underlying `StringMap<std::unique_ptr<Operation>>`.
- Construction is private and delegated to `ods::Context`.

## Control Flow

The ODS context creates dialect objects during import. Operations are inserted into a dialect map, then queried by parser/code-completion/codegen logic when PDLL source references a dialect operation.

## Dependencies

The header depends on MLIR support aliases, LLVM `STLExtras`, `SmallVector`, `StringMap`, standard strings, and the forward-declared `Operation` class.

## Integration Points

`Context.h` owns dialects and forwards operation insertion/lookup. `Operation.h` defines the operation payload stored inside each dialect.

## Risks

Returning the raw operation map exposes container shape to callers; consumers must not assume operation ordering beyond `StringMap` behavior. Private construction means tests and importers must go through `Context`, preserving uniqueness.

## Test and Build Signals

Signals include ODS context tests for dialect creation, duplicate operation insertion behavior, operation lookup by name, and PDLL completion tests scoped by dialect.
