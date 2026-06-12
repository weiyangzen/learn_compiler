# Research: sources/llvm-project/mlir/include/mlir/Bindings/Python/IRTypes.h

## Purpose
This header declares Python binding wrappers for MLIR builtin types and shaped type interfaces. It maps MLIR C API type predicates and TypeIDs into concrete Python classes and exposes the module population entry point for types.

## Important APIs/Data Structures
`mlirTypeIsAIntegerOrFloat` is an exported helper predicate. Concrete subclasses include `PyIntegerType`, `PyIndexType`, `PyFloatType`, many float width/format types (`Float4E2M1FN`, `Float6*`, `Float8*`, `BF16`, `F16`, `TF32`, `F32`, `F64`), `PyNoneType`, `PyComplexType`, `PyShapedType`, `PyVectorType`, tensor and memref types, `PyTupleType`, `PyFunctionType`, `PyOpaqueType`, and `PyDynamicType`.

Each concrete type class provides an `isaFunction`, a Python class name, optional `getTypeIdFunction`, often a builtin type `name`, inherits constructors from `PyConcreteType`, and declares `bindDerived`.

`PyIntegerType::Signedness` exposes signless/signed/unsigned integer flavor. `PyShapedType` contains `requireHasRank`. `PyVectorType` has private checked and unchecked factories supporting shape, element type, scalable flags, scalable dims, location, and context.

`populateIRTypes` binds these classes into a nanobind module.

## Control Flow
During module population, each type class's CRTP `bind` from `IRCore.h` installs cast constructors, repr, static/instance TypeID properties, type-name properties, and caster registration, then invokes `bindDerived` for factories and accessors. Runtime construction from a generic `PyType` checks the class `isaFunction` before casting.

Vector construction has checked and unchecked paths: the checked path uses a location for diagnostics, while the context path directly creates or uniquifies a type in the context. Shaped type helpers enforce rank before rank-dependent queries.

## Dependencies
The header includes `mlir-c/BuiltinTypes.h` and `IRCore.h`. It uses MLIR C API predicates, constructors, TypeID functions, builtin type names, `MlirStringRef`, `MlirType`, nanobind sequences, STL optional/vector, `PyType`, `PyMlirContext`, `PyLocation`, `DefaultingPyMlirContext`, and `DefaultingPyLocation`.

## Integration Points
These wrappers define the `mlir.ir` Python type hierarchy and register type casters through `PyGlobals` via `PyConcreteType`. Attribute wrappers, operation builders, and dialect bindings consume these type classes for Python-facing APIs.

## Risks
The list of builtin float and shaped types must stay synchronized with the MLIR C API. Incorrect `isaFunction` or TypeID wiring breaks downcasting. Shaped type APIs need to guard unranked types before dimension access. Vector scalable-dimension options must remain consistent with the underlying C API expectations.

## Test/Build Signals
Tests should cover binding and casting for each declared type, TypeID/static type name properties, integer signedness factories/accessors, all float type constructors, shaped rank checks, vector scalable and fixed-shape creation, ranked/unranked tensor and memref behavior, tuple/function/opaque/dynamic types, and `populateIRTypes`.
