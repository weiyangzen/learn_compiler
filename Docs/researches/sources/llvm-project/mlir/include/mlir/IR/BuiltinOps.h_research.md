# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinOps.h

## Purpose
`BuiltinOps.h` exposes the C++ declarations for operations in the builtin dialect. It primarily includes generated operation classes and adds LLVM pointer-like traits for `mlir::ModuleOp`.

## Important APIs/Data Structures
The header includes generated operation classes through `GET_OP_CLASSES` and `mlir/IR/BuiltinOps.h.inc`. From the paired TableGen file, the important operations are `ModuleOp` and `UnrealizedConversionCastOp`.

It includes operation implementation, owning operation references, region kind interface, symbol table, data layout, side effect, and bytecode op interface headers. The `llvm::PointerLikeTypeTraits<mlir::ModuleOp>` specialization allows LLVM ADT containers to store `ModuleOp` in pointer-like slots and declares three available low bits.

## Control Flow
Consumers include this header to use generated builtin op classes. `ModuleOp` creation, verification, parsing, printing, symbol access, region access, and data layout methods are supplied by generated declarations and out-of-line implementations. Pointer-like traits convert between `ModuleOp` and opaque pointers for LLVM utilities.

## Dependencies
This header depends on generated `BuiltinOps.h.inc`, builtin operation TableGen definitions, bytecode op interfaces, op implementation support, region interfaces, symbol table support, data layout interfaces, side-effect interfaces, and LLVM pointer-like trait support.

## Integration Points
`ModuleOp` is MLIR's top-level container for many tools, parsers, pass managers, and symbol tables. `UnrealizedConversionCastOp` is used by type conversion and dialect conversion pipelines. The pointer-like traits integrate `ModuleOp` with LLVM dense maps, pointer unions, and related ADTs.

## Risks
The generated include must match `BuiltinOps.td`; stale generated code breaks API availability. Incorrect pointer-like low-bit assumptions can corrupt LLVM ADT storage. `ModuleOp` has broad semantic importance, so trait or verifier changes can affect nearly every MLIR pipeline.

## Test/Build Signals
Build signals include successful generation and inclusion of builtin op classes. Tests should compile clients using `ModuleOp` APIs, verify `ModuleOp` can be stored in LLVM pointer-like containers, parse/print builtin ops, run symbol-table queries, and exercise bytecode interfaces for builtin operations.
