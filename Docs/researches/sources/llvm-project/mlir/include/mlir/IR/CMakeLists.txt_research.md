# Research: sources/llvm-project/mlir/include/mlir/IR/CMakeLists.txt

## Purpose
This CMake file wires MLIR IR TableGen inputs to generated headers, source fragments, interface fragments, bytecode fragments, and documentation targets. It is the build graph entry point for many generated files under `mlir/IR`.

## Important APIs/Data Structures
- `add_mlir_interface`, `add_mlir_type_interface`, and `add_mlir_generic_tablegen_target` create generated interface and aggregate TableGen targets.
- `set(LLVM_TARGET_DEFINITIONS ...)` selects the active TableGen source for subsequent `mlir_tablegen` invocations.
- `mlir_tablegen` generates `.h.inc` and `.cpp.inc` fragments for attributes, types, operations, dialects, interfaces, constraints, and bytecode.
- `add_public_tablegen_target(MLIRBuiltinTypesIncGen)` exposes builtin type generation as a public dependency.
- `add_mlir_doc` creates documentation from builtin attribute, operation, type, and interface records.

## Control Flow
CMake processes the file top to bottom. For each TableGen source, it sets `LLVM_TARGET_DEFINITIONS`, emits one or more generated include files, and then creates a named TableGen target. The flow groups related definitions: interfaces first, builtin attributes/dialect/bytecode/locations/ops/types next, tensor encoding, dialect assembly interface, and finally docs.

## Dependencies
- Depends on MLIR's CMake macros for interface, type-interface, generic TableGen, public TableGen, and documentation targets.
- Consumes TableGen files in the same directory: `SymbolInterfaces.td`, `OpAsmInterface.td`, `BuiltinAttributes.td`, `BuiltinAttributeInterfaces.td`, `BuiltinDialect.td`, `BuiltinDialectBytecode.td`, `BuiltinLocationAttributes.td`, `BuiltinOps.td`, `BuiltinTypes.td`, `BuiltinTypeInterfaces.td`, `TensorEncoding.td`, and `OpAsmDialectInterface.td`.
- Generated files are included by C++ headers and implementation files elsewhere in MLIR.

## Integration Points
- Provides generated IR fragments required by the builtin dialect, builtin ops, builtin attrs, builtin types, symbol interfaces, op assembly interfaces, and tensor encoding interfaces.
- The `MLIRBuiltinTypesIncGen` public target is a dependency anchor for code that includes generated builtin type definitions.
- Documentation generation integrates TableGen descriptions into dialect reference docs.

## Risks
- Changing target names or generated file names breaks include dependencies in C++ files.
- Missing or reordered `LLVM_TARGET_DEFINITIONS` can silently generate fragments from the wrong `.td` file.
- Public versus generic TableGen target choice matters for downstream dependency visibility.
- Adding a TableGen output without a corresponding aggregate target can make parallel builds race against missing generated includes.

## Test/Build Signals
- A successful CMake configure and Ninja build of the relevant MLIR TableGen targets is the main signal.
- Generated-file include failures point to missing `mlir_tablegen` outputs or target dependencies.
- Documentation builds exercise the `add_mlir_doc` lines for builtin attributes, ops, types, and type interfaces.
