# Research: sources/llvm-project/mlir/include/mlir/IR/OwningOpRef.h

## Purpose

`OwningOpRef.h` defines a small RAII wrapper for owning an MLIR operation-like value. It automatically erases the held operation when the wrapper is destroyed, unless ownership has been released.

## Important APIs/Data Structures

- `template <typename OpTy> class OwningOpRef` stores one `OpTy`.
- `OperationT` aliases the stored operation type.
- Constructors accept `nullptr`, an `OpTy`, or another `OwningOpRef` by move.
- The destructor calls `op->erase()` if an operation is present.
- Move assignment erases the currently held operation, then takes ownership from the source.
- `get`, `operator*`, `operator->`, and `operator bool` provide access.
- `operator OwningOpRef<Operation *>() &&` downcasts/moves an owning typed op reference to an owning generic `Operation *` reference.
- `release()` returns the held op and leaves the wrapper empty.

## Control Flow

The wrapper has exclusive move-only ownership. Construction records the operation, destruction erases it, and move operations transfer ownership via `release()`. The pointer-style access path special-cases raw pointer `OpTy` so `OwningOpRef<Operation *>` returns the pointer directly from `operator->`; typed op wrappers return the address of the stored op wrapper.

## Dependencies

The header only includes standard `<type_traits>` and `<utility>`, and forward declares `mlir::Operation`. It relies on the stored `OpTy` supporting null construction/assignment, boolean conversion, `operator->`, and for typed operations, `getOperation()`.

## Integration Points

`OwningOpRef` is used for APIs that return newly created detached operations or modules that need deterministic cleanup. It appears in pattern/PDL APIs through `OwningOpRef<ModuleOp>` and can bridge typed operation ownership to generic `Operation *` ownership.

## Risks

- This class erases, not merely deletes, the operation. Holding an inserted operation in `OwningOpRef` can remove IR unexpectedly on destruction.
- `release()` must be used when ownership transfers elsewhere; otherwise the destructor erases the operation.
- The typed-to-generic conversion assumes the typed op has `getOperation()`.
- The file comments explicitly prefer `OpBuilder` and related APIs in normal code, so this wrapper should be limited to cases where explicit detached ownership is needed.

## Test/Build Signals

This is a header-only template guarded by `MLIR_IR_OWNINGOPREF_H`. Compile-time coverage comes from users instantiating it for concrete op wrapper types and `Operation *`. Behavioral coverage should check destruction erases owned detached operations and move/release paths do not double-erase.
