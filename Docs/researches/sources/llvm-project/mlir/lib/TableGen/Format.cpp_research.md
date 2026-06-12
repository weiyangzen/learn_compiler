# Research: sources/llvm-project/mlir/lib/TableGen/Format.cpp

## Purpose
This file implements MLIR TableGen string formatting support, especially placeholder substitution for code templates. It powers `tgfmt()` style formatting used by constraint and generator code.

## Important APIs/data structures
`FmtContext` stores placeholder substitutions, including standard placeholders for builder and self. `FmtObjectBase` parses format strings into literal and replacement segments and emits formatted output. `FmtReplacement` carries placeholder kind, name, and optional transformer information. `FmtStrVecObject` supports formatting over vectors of replacement strings.

## Control Flow
`FmtContext` is populated with explicit substitutions or helpers such as `withBuilder()` and `withSelf()`. `getPlaceHolderKind()` classifies placeholders like `$_builder`, `$_self`, numeric placeholders, and symbolic substitutions. `splitFmtSegment()` scans a format segment for placeholder syntax and separates literal prefix/replacement/suffix. `parseFormatString()` repeatedly splits until no replacements remain. `format()` writes literals and resolved substitutions, reporting `<no-subst-found>`-style markers for unresolved placeholders.

## Dependencies
The file depends on `mlir/TableGen/Format.h`, LLVM `StringSwitch`, `Twine`, and standard character classification. It interacts with `raw_ostream` through the formatting object APIs declared in the header.

## Integration Points
Constraint emitters, op generators, pattern generators, and property/type helpers use this formatting layer to turn TableGen snippets containing `$_self`, `$_builder`, `$_op`, and numeric placeholders into generated C++ expressions.

## Risks
Placeholder parsing is custom and sensitive to exact syntax. Consumers sometimes use unresolved-substitution markers to make logic decisions, so marker text changes can alter codegen behavior. Formatting is not a C++ parser; malformed template snippets can pass through until generated C++ compilation.

## Test/build signals
Generated-code tests that exercise TableGen format substitution are the primary signal. Build failures in generated verifier or rewrite code often indicate bad placeholder expansion.
