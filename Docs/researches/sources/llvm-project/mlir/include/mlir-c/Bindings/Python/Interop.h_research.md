# Research: sources/llvm-project/mlir/include/mlir-c/Bindings/Python/Interop.h

## Purpose
This header provides inline C helpers and constants for exchanging MLIR C API objects with the MLIR Python bindings via Python capsules.

## Important APIs/Data Structures
Important data are capsule-name macros such as `MLIR_PYTHON_CAPSULE_CONTEXT`, `MLIR_PYTHON_CAPSULE_OPERATION`, and `MLIR_PYTHON_CAPSULE_TYPE`, plus attribute-name macros such as `_CAPIPtr`, `_CAPICreate`, `maybe_downcast`, and caster registration names. It defines inline `ToCapsule` and `CapsuleTo` helpers for affine expressions/maps, attributes, blocks, contexts, dialect registries, locations, modules, frozen rewrite pattern sets, pass managers, operations, type IDs, types, integer sets, execution engines, and values.

## Control Flow
Each `ToCapsule` helper wraps the opaque C API pointer with `PyCapsule_New` under the expected capsule name. Each `CapsuleTo` helper calls `PyCapsule_GetPointer` with that name and returns the corresponding C API wrapper struct. The header itself performs no ownership transfer except documenting Python factory semantics for `_CAPICreate`.

## Dependencies
Dependencies are Python/pybind availability, affine expression/map C APIs, execution engine, IR, integer set, pass, and rewrite C APIs. On non-MSVC builds it includes `Python.h` directly; on MSVC it relies on prior pybind11 inclusion.

## Integration Points
It integrates native extensions with the Python package layout through `MLIR_PYTHON_PACKAGE_PREFIX`, allowing projects to isolate package-qualified capsule names. It is the bridge used when Python objects expose or consume raw MLIR C API pointers.

## Risks
Risks include capsule-name mismatch, pointer lifetime misuse because most capsules do not extend owner lifetimes, and platform-specific include ordering on Windows. Failed `PyCapsule_GetPointer` sets a Python error and returns a null wrapper, so callers must check the relevant null predicate.

## Test/Build Signals
Build signals are standalone inline definitions guarded by `MLIR_C_BINDINGS_PYTHON_INTEROP_H`. Tests should round-trip each supported wrapper through a capsule and verify bad capsule names produce null wrappers and Python errors.
