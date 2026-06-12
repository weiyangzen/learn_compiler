# Research: sources/llvm-project/mlir/lib/Bindings/Python/IRCore.cpp

## Purpose

`IRCore.cpp` implements the main nanobind surface for the MLIR Python `ir` module. It exposes core MLIR IR concepts to Python: contexts, modules, operations, op views, regions, blocks, insertion points, locations, diagnostics, attributes, types, values, symbol tables, dialect lookup, dynamic operation traits, debug flags, and container-like wrappers around C API lists.

The file is the bridge between MLIR C API handles and Python object lifetimes. It handles parsing, printing, bytecode emission, verification, default context/location/insertion-point resolution, error capture into `MLIRError`, downcasting through `PyGlobals`, and C API capsule interop.

## Important APIs/data structures

- Context and global state bindings: `PyMlirContext`, `DefaultingPyMlirContext`, `PyThreadContextEntry`, `PyGlobalDebugFlag`, `PyThreadPool`, and `PyGlobals` registration helpers.
- Diagnostics and errors: `PyDiagnostic`, `PyDiagnostic::DiagnosticInfo`, `PyDiagnosticHandler`, `PyMlirContext::ErrorCapture`, `MLIRError`, and `formatMLIRError()`.
- IR ownership wrappers: `PyModule`, `PyOperation`, `PyOperationBase`, `PyOpView`, `PyRegion`, `PyBlock`, `PyInsertionPoint`, and `PyAsmState`.
- Value, type, and attribute wrappers: `PyValue`, `PyBlockArgument`, `PyOpResult`, `PyType`, `PyTypeID`, `PyAttribute`, `PyNamedAttribute`, and location subclasses such as `PyUnknownLocation`, `PyFileLineColLocation`, `PyNameLocation`, `PyCallSiteLocation`, and `PyFusedLocation`.
- Container adapters: `PyRegionList`, `PyBlockList`, `PyOperationList`, `PyOpResultList`, `PyBlockArgumentList`, `PyOpOperandList`, `PyOpOperands`, `PyOpSuccessors`, `PyBlockSuccessors`, `PyBlockPredecessors`, `PyOpAttributeMap`, `PyBlockIterator`, `PyOperationIterator`, and `PyOpOperandIterator`.
- Operation construction helpers: `PyOperation::create()`, `PyOperation::parse()`, `PyOpView::buildGeneric()`, `populateResultTypes()`, `getOpResultOrValue()`, `getUniqueResult()`, and `maybeInsertOperation()`.
- Symbol and dialect helpers: `PySymbolTable`, `PyDialects`, `PyDialect`, `PyDialectDescriptor`, `PyDialectRegistry`, `createCustomDialectWrapper()`, and registration decorators for dialects, operations, op adaptors, type casters, and value casters.
- Dynamic extensibility: `PyDynamicOpTrait`, `PyDynamicOpTraits::IsTerminator`, `PyDynamicOpTraits::NoTerminator`, and `PyAttrBuilderMap`.

## Control Flow

Binding setup starts in `populateRoot()` for module-level globals, decorators, traceback-location controls, and type variables, then `populateIRCore()` installs enums, classes, container adapters, debug helpers, dynamic traits, and `MLIRError`.

Context flow is thread-local. `Context`, `Location`, and `InsertionPoint` context managers push `PyThreadContextEntry` frames; defaulting wrappers resolve the current frame when APIs omit `context=`, `loc=`, or `ip=`. Nested frames inherit insertion point and location when they share the same context.

Parsing and creation wrap C API calls with `PyMlirContext::ErrorCapture`. `Module.parse`, `Operation.parse`, `Type.parse`, and `Attribute.parse` capture error diagnostics and raise `MLIRError` with materialized `DiagnosticInfo` records. `Operation.create` validates Python operands, results, attributes, successors, region counts, and locations before filling `MlirOperationState`; after the state is handed to MLIR, it avoids further throwing until ownership is clear.

Generic op construction goes through `PyOpView::buildGeneric()`. It interprets ODS region metadata plus operand/result segment specs, flattens variadic operands and results, synthesizes `operandSegmentSizes` and `resultSegmentSizes` attributes, delegates to `PyOperation::create()`, and optionally inserts the detached operation at an explicit or current insertion point.

Lifetime flow distinguishes attached and detached operations. Detached operations are owned by Python and destroyed on wrapper destruction; attached operations are invalidated when their parent IR is erased. Modules are interned per context in a live-module map; contexts are interned globally by raw context pointer. Regions, blocks, values, and list wrappers keep a parent operation reference so the backing IR remains reachable.

Printing and traversal flow through MLIR C callbacks. `print()`, `get_asm()`, and `write_bytecode()` build MLIR printing flags and use `PyFileAccumulator`; `walk()` forwards MLIR walk callbacks to Python and converts Python exceptions into a delayed C++ exception after traversal.

## Dependencies

This file depends on nanobind, `mlir/Bindings/Python/IRCore.h`, `Globals.h`, `NanobindUtils.h`, and C API headers for IR, diagnostics, debug flags, builtin attributes, extensible dialects, support, and Python capsule interop.

It relies on helper infrastructure declared outside this file: `PyGlobals` for dialect/op/type/value registries, `Sliceable` container behavior, `BaseContextObject` lifetime references, `PyFileAccumulator` and `PyPrintAccumulator` callback plumbing, `toMlirStringRef()`, C API capsule constants, and concrete attribute/type/location classes registered by other binding files.

## Integration Points

`IRCore.cpp` is the foundation used by dialect-specific binding modules. Generated or handwritten dialect classes register with `register_dialect`, `register_operation`, `register_op_adaptor`, type casters, and value casters; `PyOperation::createOpView()` consults `PyGlobals` to return concrete op-view subclasses when available.

The file integrates with MLIR core through the C API for context configuration, dialect loading, parsing, operation mutation, printing, verification, symbol tables, location construction, dynamic traits, type IDs, and value use replacement. It also exposes capsule import/export for C API interop with other Python extension modules.

Diagnostic handlers integrate Python callbacks into MLIR diagnostic emission. Location traceback controls integrate Python frame introspection with MLIR `Location` objects, optionally wrapping or replacing explicit locations depending on `_Globals` settings.

## Risks

Ownership and invalidation are the highest-risk areas. Misclassifying an operation as attached or detached can leak, double-free, or leave valid-looking Python wrappers around destroyed IR. Module capsule import has an explicit `_clear_mlir_module()` escape hatch because ownership transfer can otherwise double-free the underlying module.

Default context, location, and insertion-point resolution is thread-local and stack-based; unbalanced context managers or mismatched frame checks can create confusing runtime failures. Insert-at-end refuses blocks with known terminators to avoid later MLIR assertions.

Operation construction carefully validates before mutating `MlirOperationState`; adding throws after owned regions or state data are attached can leak. Segment-size synthesis also rejects manual segment attributes in `PyOpView::buildGeneric()`, so changes must preserve generated-op builder semantics.

Callback paths must handle Python exceptions and GIL acquisition correctly. Diagnostic handlers, symbol-table walking, operation walking, and dynamic trait verification all cross from C callbacks back into Python. Reference-counting bugs in callback user data would be hard to diagnose.

Downcasting depends on `TypeID` and dialect lookup through `PyGlobals`; missing or wrong registrations fall back to generic wrappers or construct incorrect concrete wrappers. Traceback-based location construction uses CPython frame APIs and version-specific fields, with a limited-API fallback to unknown locations.

## Test/build signals

Build signals include successful compilation of the MLIR Python bindings with nanobind and the MLIR C API headers, including CPython version branches for traceback location support.

Runtime test signals include successful import of the `ir` module; creation and destruction of contexts/modules without live-count leaks; parsing and printing modules, operations, types, and attributes; round-tripping C API capsules; correct `MLIRError` diagnostic contents; correct context manager behavior for `Context.current`, `Location.current`, and `InsertionPoint.current`; and safe invalidation after `erase()` or symbol-table erasure.

Builder tests should cover `Operation.create`, `OpView.build_generic`, ODS segment size synthesis, result type inference toggling, insertion into blocks with and without terminators, operation cloning, moving, walking, and verification failure capture. Container tests should cover indexing, negative indexing, slicing, iteration, mutation of operands/successors/attributes, and value use replacement. Integration tests should verify custom dialect/op registration, type/value caster downcasts, dynamic trait attachment, diagnostic handler callbacks, bytecode writing, and traceback-location options.
