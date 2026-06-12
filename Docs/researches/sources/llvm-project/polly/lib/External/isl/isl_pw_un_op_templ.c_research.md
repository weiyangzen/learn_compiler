# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_un_op_templ.c

## Purpose
Provides shared unary-operation machinery for piecewise objects.

## Important APIs and Data Structures
Defines a static `PW_un_op` helper that applies an element-level unary callback to every piece's base expression.

## Control Flow
The helper copy-on-writes the piecewise object, iterates over pieces, takes each base expression, calls the provided operation, and restores the result to the same piece.

## Dependencies
Includes `isl_pw_macro.h`; depends on generated piece accessors and element ownership conventions. Local file signals: 73 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Used by operations such as negation and other element-wise transforms to avoid duplicating traversal code.

## Risks
The callback must preserve element space compatibility. Any failure mid-loop must free the whole piecewise object without leaking taken bases.

## Test and Build Signals
Tests for each unary operation using this helper indirectly validate it; failure injection around allocation/callback errors is valuable.
