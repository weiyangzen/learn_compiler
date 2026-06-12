# Research: sources/llvm-project/mlir/include/mlir/Bindings/Python/IRCore.h

## Purpose
This header declares the core MLIR Python binding object model. It wraps contexts, modules, operations, regions, blocks, insertion points, types, attributes, locations, values, affine constructs, symbol tables, diagnostics, collections, dynamic operation traits, and root module population.

## Important APIs/Data Structures
`PyObjectRef<T>` couples a C++ wrapper pointer with a strong Python object reference. It is the central lifetime token for objects such as contexts, modules, and operations.

`PyThreadContextEntry`, `DefaultingPyMlirContext`, and `DefaultingPyLocation` implement Python context-manager defaults for context, insertion point, and location. `PyThreadPool` wraps `MlirLlvmThreadPool`.

`PyMlirContext` uniques wrappers per `MlirContext`, owns live module tracking, supports capsules, diagnostic handlers, context-manager entry/exit, and `ErrorCapture`. `BaseContextObject` keeps a strong context reference for context-owned wrappers.

`PyLocation` and `PyConcreteLocation` wrap locations and concrete location subclasses (`UnknownLoc`, `FileLineColLoc`, `NameLoc`, `CallSiteLoc`, `FusedLoc`). `PyDiagnostic`, `PyDiagnosticHandler`, `PyDiagnosticSeverity`, `PyWalkResult`, and `PyWalkOrder` expose diagnostics and operation walk control.

`PyModule`, `PyOperationBase`, `PyOperation`, and `PyOpView` represent top-level modules, raw operations, and ODS-style Python operation views. Operations track attached/detached and valid/invalid state, parent keep-alives, capsules, parsing, creation, clone, erase, verification, movement, walking, printing, and bytecode writing.

`PyRegion`, `PyBlock`, `PyInsertionPoint`, `PyAsmState`, `PyType`, `PyTypeID`, `PyConcreteType`, `PyAttribute`, `PyNamedAttribute`, `PyConcreteAttribute`, `PyStringAttribute`, `PyValue`, `PyConcreteValue`, `PyOpResult`, `PyBlockArgument`, `PyAffineExpr`, `PyAffineMap`, `PyIntegerSet`, and `PySymbolTable` expose the main IR entities.

Collection wrappers include region, block, operation, operand, result, argument, successor, predecessor, and attribute containers. `PyOpAdaptor` supports generated operation adaptor classes. `PyDynamicOpTrait` and concrete dynamic traits attach runtime traits to extensible operations. `MLIRError`, `PyAttrBuilderMap`, `getUniqueResult`, `populateIRCore`, and `populateRoot` complete the public surface.

## Control Flow
Most wrappers are constructed from MLIR C API handles plus a context or parent keep-alive. Context-owned immutable objects retain a context reference. IR-owned entities such as regions, blocks, and values retain the owning operation reference and validate through the parent operation.

Operation creation can parse source, create detached operations, or build generic operations with operands, results, attributes, successors, regions, location, insertion point, and optional type inference. When operations attach to parents, ownership and lifetime transition from detached Python-owned state to parent-owned state. Erasing or invalidating an operation makes future access fail.

CRTP binding bases implement common Python class registration, cast constructors, repr printing, static and instance TypeID properties, and caster registration through `PyGlobals`. Downcasting uses registered type/value/attribute casters and `MLIR_PYTHON_MAYBE_DOWNCAST_ATTR`.

Collections provide Python sequence-like behavior over C-API lists. Some lists are random-access by construction, while block and operation lists are optimized for forward iteration because the C API exposes linked-list traversal.

## Dependencies
The header depends on `Globals.h`, `NanobindUtils.h`, many MLIR C API headers (`AffineExpr`, `AffineMap`, `BuiltinAttributes`, `Debug`, `Diagnostics`, `ExtensibleDialect`, `IR`, `IntegerSet`, `Support`, `Transforms`), and `Nanobind.h`/`NanobindAdaptors.h`. It uses nanobind, Python C API reference counts, MLIR C handles, STL optional/vector/variant/tuple/function, and internal helpers such as `Defaulting`, `Sliceable`, and `PyPrintAccumulator`.

## Integration Points
This is the foundation for the `mlir.ir` Python package and for generated dialect bindings. `IRAttributes.h`, `IRTypes.h`, `IRInterfaces.h`, and out-of-tree nanobind modules depend on these wrappers. Capsule methods interoperate with MLIR C API extension modules. `PyGlobals` provides class and caster registration for downcasting and dialect-specific behavior.

## Risks
The main risk is lifetime correctness across Python objects and MLIR-owned IR. Detached-to-attached transitions, module invalidation, operation erasure, block/value parent references, and capsule ownership transfer must be exact to avoid double frees or dangling handles. Diagnostic objects are only valid during callbacks unless materialized. Thread-local context stacks must stay balanced across context-manager exits and exceptions.

Collection wrappers can expose stale objects if parent operations become invalid. Attribute/type/value CRTP casts rely on correct `isaFunction` declarations and TypeID registration. Symbol table operations erase IR and must update operation validity.

## Test/Build Signals
Tests should cover context uniquing and live counts, module ownership and capsule transfer, operation parse/create/attach/detach/erase/clone/verify/move, parent keep-alives, invalid-access errors, default context/location/insertion-point stacks, diagnostics and error capture, all concrete location/type/attribute/value casts, collection slicing and mutation, symbol table lookup/insert/erase/rename/replace uses, bytecode and asm printing, operation walking, dynamic trait attachment, and `populateIRCore`/`populateRoot`.
