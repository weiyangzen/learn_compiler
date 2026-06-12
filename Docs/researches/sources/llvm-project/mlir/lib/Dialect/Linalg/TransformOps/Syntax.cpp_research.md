# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/TransformOps/Syntax.cpp

## Purpose

This file implements small custom parser/printer helpers for Linalg transform op syntax. The helpers support a semi-functional type form that may omit result types in some cases.

## Important APIs/data structures

- `parseSemiFunctionType(OpAsmParser &, Type &, Type &, bool)` parses one argument type and optionally one result type.
- `parseSemiFunctionType(OpAsmParser &, Type &, SmallVectorImpl<Type> &)` parses one argument type and zero, one, or multiple result types.
- `printSemiFunctionType` prints either a bare argument type or `(arg) -> result` style syntax.
- `OpAsmParser`, `OpAsmPrinter`, `Type`, and `TypeRange` provide the MLIR assembly integration.

## Control Flow

The single-result parser initializes output types to null, optionally consumes a left parenthesis when results are optional, parses the argument type, and returns early when no parenthesized function form was present. When the function form is present, it requires `) ->` and a result type.

The multi-result parser similarly parses an argument type and returns early without a result list when no opening parenthesis was present. If a result list exists, it supports either a single type or a parenthesized type list. The printers mirror this syntax by printing a bare argument type when there are no results and function-like syntax when results exist.

## Dependencies

The implementation depends only on the Linalg transform syntax header, MLIR op implementation support, and LLVM interleaved range printing.

## Integration Points

Generated transform op assembly formats can call these helpers for compact type syntax. The helpers are linked into `MLIRLinalgTransformOps` and used by op definitions that need this custom type grammar.

## Risks

The grammar is intentionally compact, so ambiguity is possible if an op format places another token where an optional result type could begin. The single-result overload asserts that a result is present when `resultOptional` is false, so callers must keep parser and printer contracts aligned.

## Test/build signals

Parser/printer round-trip tests for ops using semi-function type syntax are the best signal. Build failures would indicate mismatches between generated assembly-format declarations and the helper signatures.
