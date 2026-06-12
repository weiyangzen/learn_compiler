# Research: sources/llvm-project/mlir/include/mlir/Support/ADTExtras.h

## Purpose
This header provides small MLIR-specific ADT helpers. Its current public utility is a copy-on-write `ArrayRef` wrapper used by type builder code.

## Important APIs/Data Structures
`CopyOnWriteArrayRef<T>` stores either a non-owning `ArrayRef<T>` or owned `SmallVector<T>`. It supports assignment from `ArrayRef`, `insert`, `erase`, `set`, `size`, `empty`, and implicit conversion back to `ArrayRef<T>`.

## Control Flow
Callers initialize the wrapper around an existing array. Read-only uses keep the non-owning reference. Mutating operations call `ensureCopy` unless erasing from the front or back can be represented by dropping from the non-owning view. Once copied, future accesses use owned storage.

## Dependencies
It depends on `mlir/Support/LLVM.h`, LLVM `ArrayRef`, and `SmallVector`.

## Integration Points
The comment identifies MLIR type builders as the main user, where builder code may receive an existing shape or parameter array and only copy it when modifications are needed.

## Risks
An empty non-owning view is indistinguishable from already-owned empty storage, so `isNonOwning` treats empty views as not owning. The wrapper must not allow `nonOwning` to reference `owningStorage`, because copies of the wrapper could dangle. Input `ArrayRef` storage must outlive non-mutating wrapper use.

## Test/Build Signals
Tests should cover non-mutating conversion, insert and set copy behavior, front and back erase without copying, middle erase with copying, empty arrays, and copying a wrapper after mutation.
