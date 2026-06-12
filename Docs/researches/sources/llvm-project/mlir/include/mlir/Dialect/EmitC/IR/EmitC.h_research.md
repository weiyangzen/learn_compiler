# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitC.h

## Purpose
Declares the public C++ surface for the EmitC dialect, including generated dialect, enum, type, attribute, and operation classes plus utility predicates.

## Important APIs/Data Structures
Important local APIs are `buildTerminatedBody`, `isSupportedEmitCType`, `isSupportedIntegerType`, `isIntegerIndexOrOpaqueType`, `isSupportedFloatType`, `isPointerWideType`, `isFundamentalType`, `Placeholder`, and `ReplacementItem`. Generated classes are included via `EmitCDialect.h.inc`, `EmitCEnums.h.inc`, `EmitCAttributes.h.inc`, `EmitCTypes.h.inc`, and `EmitC.h.inc`.

## Control Flow
The header itself has no algorithmic pass flow; it establishes include order and exposes predicates used by verifiers, builders, and type constraints.

## Dependencies
Depends on bytecode, EmitC interfaces, builders, builtin ops/types, dialect support, cast/control-flow/function/side-effect interfaces, generated includes, and `<variant>`.

## Integration Points
Included by EmitC op implementations, transforms, conversions, and C/C++ emission code.

## Risks
Predicate behavior is part of verifier semantics; changing supported type definitions can invalidate existing EmitC IR or permit C/C++ that cannot be emitted.

## Test/Build Signals
Compilation of EmitC users validates generated include consistency. Parser/printer, verifier, and C emission tests exercise the exposed op/type/attribute surface.
