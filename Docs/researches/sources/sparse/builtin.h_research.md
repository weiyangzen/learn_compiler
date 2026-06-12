# Research: sources/sparse/builtin.h

## Purpose
This header declares the builtin registration table shape and public builtin registration entry points.

## Important APIs/data structures
`struct builtin_fn` contains a name, return type, variadic flag, up to six argument type pointers plus a null-tail member, and an optional `symbol_op`. It declares `declare_builtins` and external `generic_int_op`.

## Control flow
No executable flow lives here; implementation uses table rows to create builtin function symbols.

## Dependencies
It includes `symbol.h` for `struct symbol` and `struct symbol_op`.

## Integration points
Target backends can define builtin tables using this struct and pass them through `declare_builtins`.

## Risks
The fixed argument array limits directly encoded prototype width. The `_args_null_tail` member helps ensure a null terminator but table initializers must remain correct.

## Test/build signals
Compilation of `builtin.c` and target builtin providers verifies the struct layout and declarations.
