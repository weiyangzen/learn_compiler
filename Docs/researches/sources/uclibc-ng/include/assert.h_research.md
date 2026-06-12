# Research: sources/uclibc-ng/include/assert.h

## Purpose
This header implements the ISO C `assert` macro and C11 `static_assert` mapping for uClibc.

## Important APIs/Data Structures
It undefines any prior `assert state on reinclusion`, `defines __ASSERT_VOID_CAST`, `declares the noreturn internal __assert function when NDEBUG is not set`, `maps assert(expr) to either no-op or failure call`, `and selects __ASSERT_FUNCTION from __PRETTY_FUNCTION__`, `__func__`, or null.

## Control Flow
At runtime, enabled `assert(expr)` evaluates `expr`; false results call `__assert` with expression text, file, line, and function. With `NDEBUG`, the expression is not evaluated.

## Dependencies
It depends on `<features.h>`, compiler feature macros, and an implementation of `__assert`.

## Integration Points
All C/C++ consumers include this for diagnostics. uClibc internals hide `__assert` through `libc_hidden_proto`.

## Risks
Side effects inside `assert` disappear when `NDEBUG` is defined. The header intentionally supports reinclusion semantics, so edits must preserve undef/redefine behavior.

## Test/Build Signals
Compile with and without `NDEBUG`; a failing assertion should abort through `__assert`, while disabled assertions should generate no expression evaluation.
