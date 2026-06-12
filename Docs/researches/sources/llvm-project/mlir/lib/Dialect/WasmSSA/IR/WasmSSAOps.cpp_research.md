# Research: sources/llvm-project/mlir/lib/Dialect/WasmSSA/IR/WasmSSAOps.cpp

## Purpose
This file implements custom WasmSSA operation behavior: parsing/printing, builders, result type inference, and verification for function, global, local, control-flow, and bit reinterpretation operations.

## Important APIs/data structures
- Custom parse/print helpers include `parseElseRegion`, `printElseRegion`, and `parseImportOp`.
- `FuncOp` implements `addEntryBlock`, a builder from symbol/function type, custom parse/print for optional `exported`, and `verifyBody` for local-ref entry arguments.
- `GlobalOp` and `GlobalImportOp` implement custom assembly formats and export/mutability attributes.
- `GlobalGetOp::verifySymbolUses` enforces WebAssembly constant-expression restrictions for imported immutable globals.
- `LocalOp`, `LocalGetOp`, and `LocalTeeOp` infer local reference or element result types; `LocalSetOp` and `LocalTeeOp` verify element type consistency.
- Label methods on `BlockOp`, `BlockReturnOp`, `IfOp`, and `LoopOp` provide interface hooks.

## Control Flow
Parsing of import-like ops reads string import/module names, `from`/`as` keywords, and symbol names. Function parsing optionally consumes `exported`, then delegates to `function_interface_impl::parseFunctionOp` while converting local-reference argument types back into the stored function signature. Verification checks function entry blocks, extend-low-bit widths, local read/write type agreement, global-get constant context rules, and reinterpret bit-width compatibility. Printing mirrors the custom parse formats, temporarily hiding the exported attribute for generic function printing.

## Dependencies
The implementation depends on WasmSSA IR/interfaces, MLIR attributes/builders/diagnostics/dialect/region/symbol table support, FunctionImplementation utilities, and LLVM casting/logical-result helpers. It includes generated operation classes from `WasmSSAOps.cpp.inc`.

## Integration Points
This file is the operational core of `MLIRWasmSSADialect`. It connects generated TableGen op declarations to MLIR parser/printer/verifier behavior and to WasmSSA interfaces from `WasmSSAInterfaces.cpp`. Symbol-table integration is used for imports/globals/functions.

## Risks
Custom parsers update `ParseResult res` repeatedly and must return failures at the right point; missed failures can produce confusing diagnostics. Function entry block verification depends on `LocalRefType` wrapping function arguments. `FuncOp::print` mutates the exported attribute around generic printing, so future changes must preserve exception-safe restoration assumptions. Constant global verification only applies in constant initializer parents, so trait placement matters.

## Test/build signals
Parser/printer round-trip tests for exported functions/globals, imports, else regions, locals, and custom types are important. Verifier tests should cover mismatched local types, invalid extend widths, invalid reinterpret bit widths, malformed function entry blocks, and illegal constant global initializers.
