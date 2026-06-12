# Research: sources/llvm-project/mlir/include/mlir/TableGen/Format.h

## Purpose
This header declares MLIR TableGen's lightweight formatting system for C++ code-generation templates.

## Important APIs/Data Structures
`FmtContext` stores substitutions for builtin placeholders `$_builder` and `$_self` plus custom placeholders. `FmtReplacement` represents parsed literal, positional, positional range, and special placeholder segments. `FmtObjectBase`, `FmtObject`, and `FmtStrVecObject` hold parsed format data and type-erased adapters. `tgfmt` constructs formatting objects from parameter packs or string vectors.

## Control Flow
A generator calls `tgfmt` with a format string, optional context, and values. The format string is parsed into replacements. When formatted, positional placeholders use parameter adapters, range placeholders join multiple parameters, and special placeholders query `FmtContext`. Missing substitutions are emitted with a marker for debugging.

## Dependencies
It depends on `LLVM.h`, LLVM dense/string maps, and LLVM `format_adapter` infrastructure.

## Integration Points
TableGen emitters use `tgfmt` to substitute C++ expressions into predicates, builders, verifiers, and error messages without conflicting with C++ braces.

## Risks
The format string is stored as `StringRef`, so its backing storage must outlive the format object. Missing substitutions are not hard failures. Escaping literal dollars requires `$$`, and unsupported placeholder syntax can leak into generated code.

## Test/Build Signals
Tests should cover positional placeholders, repeated parameters, ranges, builtin and custom placeholders, missing substitutions, dollar escaping, move construction, and vector-based formatting.
