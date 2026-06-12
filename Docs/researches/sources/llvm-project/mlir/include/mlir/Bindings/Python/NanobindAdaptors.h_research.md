# Research: sources/llvm-project/mlir/include/mlir/Bindings/Python/NanobindAdaptors.h

## Purpose
This header declares nanobind interop adaptors that let in-tree and out-of-tree MLIR Python extensions exchange MLIR C API handles with the core Python API. It provides type casters for common `Mlir*` handles and helpers for defining pure Python subclasses backed by MLIR C API predicates.

## Important APIs/Data Structures
`irModule()` lazily imports the core MLIR Python `ir` module. `mlirApiObjectToCapsule` extracts an MLIR C API capsule either from a direct Python capsule or from the `MLIR_PYTHON_CAPI_PTR_ATTR` attribute. `pyErrClearIfFalse` clears Python errors after failed capsule conversion.

Nanobind `type_caster` specializations support `MlirAffineMap`, `MlirAttribute`, `MlirBlock`, `MlirContext`, `MlirDialectRegistry`, `MlirLocation`, `MlirModule`, `MlirFrozenRewritePatternSet`, `MlirOperation`, `MlirValue`, `MlirPassManager`, `MlirTypeID`, `MlirType`, and `MlirStringRef`. Some support both Python-to-C++ and C++-to-Python conversion; ownership-heavy types are more limited.

`pure_subclass` creates Python classes derived from arbitrary Python superclasses and installs methods, read-only properties, static methods, and class methods via nanobind functions.

`mlir_attribute_subclass`, `mlir_type_subclass`, and `mlir_value_subclass` create Python subclasses of `mlir.ir.Attribute`, `mlir.ir.Type`, and `mlir.ir.Value` with casting `__new__`, `isinstance` helpers, repr forwarding, optional static TypeID access, and optional type-caster registration.

## Control Flow
When nanobind binds a function accepting an MLIR C API handle, the corresponding `from_python` caster extracts a capsule, converts it with the MLIR Python interop C API, validates non-null handles, and returns false on failure with cleared Python error state. For defaultable `MlirContext` and `MlirLocation`, `None` resolves through the current Python context/location where supported.

When a C++ function returns a supported handle, `from_cpp` wraps it in an MLIR Python capsule and calls the core Python class factory attribute, often followed by `maybe_downcast` for attributes, types, and values.

Subclass helpers dynamically create a Python class, install a casting constructor that validates the raw MLIR handle with an `isaFunction`, and optionally register TypeID-based downcasters in the core `ir` module.

## Dependencies
The header includes MLIR C API diagnostics and IR headers, `Nanobind.h`, `mlir-c/Bindings/Python/Interop.h`, and `NanobindUtils.h`. It uses nanobind internals, Python capsule APIs, MLIR Python interop capsule converters, `SafeInit`, and macros such as `MAKE_MLIR_PYTHON_QUALNAME`, `MLIR_PYTHON_CAPI_FACTORY_ATTR`, and `MLIR_PYTHON_MAYBE_DOWNCAST_ATTR`.

## Integration Points
This file is the recommended interop layer for dialect extension modules and other C++ nanobind modules that want to accept or return MLIR Python IR objects without depending on core binding implementation classes. It connects C API handles to the public Python API and supports extension-defined attribute/type/value subclasses.

## Risks
Ownership semantics differ by handle type. Returning modules or operations through capsules can imply ownership transfer or wrapper creation behavior that extension authors must understand. `None` context resolution can only warn and fail in caster code because it cannot throw normally. Dynamic subclass creation depends on core module import order; constructors that use provided superclasses avoid recursive initialization in same-module cases.

## Test/Build Signals
Tests should cover Python-to-C++ and C++-to-Python casting for each supported handle, null-handle rejection, `None` context/location behavior, maybe-downcast on returned attributes/types/values, pass manager and frozen rewrite pattern set casts, pure subclass method/property installation, custom attribute/type/value subclass casting failures and successes, static TypeID registration, and out-of-tree extension module usage.
