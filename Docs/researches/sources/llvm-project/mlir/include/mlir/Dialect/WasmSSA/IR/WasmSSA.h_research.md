# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/WasmSSA.h

## Purpose
This is the public C++ include header for the WasmSSA dialect. It stitches together generated dialect, type, interface, constraint, and operation declarations so clients can include one header for WasmSSA IR definitions.

## Important APIs/Data Structures
The file includes generated `WasmSSAOpsDialect.h.inc`, generated type classes through `GET_TYPEDEF_CLASSES` and `WasmSSAOpsTypes.h.inc`, `WasmSSAInterfaces.h`, generated type constraint functions inside `mlir::wasmssa`, and generated operation classes through `GET_OP_CLASSES` and `WasmSSAOps.h.inc`.

## Control Flow
There is no runtime control flow. Compile-time include ordering is the main behavior: dialect first, types second, interfaces and general MLIR operation interfaces next, constraints in namespace scope, then op classes.

## Dependencies
It depends on bytecode op interface support, `mlir/IR/Dialect.h`, symbol table support, call/function/infer-type interfaces, generated WasmSSA includes, and `WasmSSAInterfaces.h`.

## Integration Points
Consumers of the WasmSSA dialect include this file to access generated op classes, type classes, dialect registration declarations, and verifier constraint helpers. It is the natural include for passes or conversions that inspect or build WasmSSA IR.

## Risks
Generated include names and macro ordering must match the `add_mlir_dialect` output. Moving constraints outside the `mlir::wasmssa` namespace would change lookup and generated helper integration.

## Test/Build Signals
Build should compile this header after TableGen has emitted all included `.inc` files. Include-what-you-use or smoke tests should be able to include `WasmSSA.h` and instantiate generated operation/type references.
