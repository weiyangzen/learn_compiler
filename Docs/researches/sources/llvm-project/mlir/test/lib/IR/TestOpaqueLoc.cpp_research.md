# Research: sources/llvm-project/mlir/test/lib/IR/TestOpaqueLoc.cpp

## Purpose
This file tests `OpaqueLoc` storage, fallback locations, typed underlying-location retrieval, and diagnostic formatting for opaque locations.

## Important APIs/Data Structures
- `MyLocation` is a small test payload with an explicit MLIR type ID for `MyLocation *`.
- `TestOpaqueLoc` is an `OperationPass<ModuleOp>` registered as `test-opaque-loc`.
- It uses `OpaqueLoc::get`, `OpaqueLoc::getUnderlyingLocationOrNull`, `OpBuilder::clone`, and `ScopedDiagnosticHandler`.

## Control Flow
The pass walks module body operations, assigns each an opaque location without fallback, and clones non-top-level non-terminator operations twice: once with a typed fallback opaque location and once with a `void *` opaque location. It then installs a diagnostic handler and emits an op error for every operation to print underlying opaque-location information.

## Dependencies
The file depends on MLIR builders, builtin ops, pass support, and explicit type ID macros.

## Integration Points
`registerTestOpaqueLoc()` exposes this location behavior to tests that inspect printed diagnostics and serialized fallback locations.

## Risks
The pass stores underlying pointers in `unique_ptr` objects local to the pass; diagnostics must be emitted before the storage is destroyed. It also mutates and clones IR substantially, so it is test-only.

## Test/Build Signals
Expected signals are diagnostics prefixed with `MyLocation: <id>` or `nullptr`, plus printed op errors showing how opaque locations resolve.
