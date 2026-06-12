# Research: sources/llvm-project/mlir/include/mlir/Dialect/X86/X86Dialect.h

## Purpose
This is the public C++ include header for the X86 dialect. It gathers generated interface, dialect, type, and operation declarations and defines a namespace alias for AMX tile types.

## Important APIs/Data Structures
The header includes generated `X86Interfaces.h.inc`, `X86Dialect.h.inc`, generated type classes through `GET_TYPEDEF_CLASSES` and `X86Types.h.inc`, and generated operation classes through `GET_OP_CLASSES` and `X86.h.inc`. It aliases `mlir::x86::amx::TileType` to `mlir::x86::AMXTileType`.

## Control Flow
There is no runtime control flow. Include order ensures interfaces are available before dialect/type/op declarations that reference them.

## Dependencies
It depends on bytecode op interface, LLVM conversion pattern support, LLVM dialect, built-in types, dialect/op infrastructure, pattern matching, infer type, side effect interfaces, and generated X86 includes.

## Integration Points
Passes, conversions, and clients that use X86 ops include this header. The AMX alias provides a nested namespace shape matching AMX operation namespaces.

## Risks
Generated include availability and ordering are critical. The AMX alias is API surface; removing it could break clients expecting `x86::amx::TileType`.

## Test/Build Signals
Build should compile this header after X86 TableGen targets. Include smoke tests should be able to reference generated dialect classes, op classes, and `x86::amx::TileType`.
