# Research: sources/newlib-cygwin/newlib/libc/include/alloca.h

## Purpose
This header declares or maps stack allocation through `alloca`. It is arranged for inclusion directly or through `stdlib.h`.

## Important APIs/data structures
For GCC, `alloca(size)` is defined as `__builtin_alloca(size)`. For non-GCC compilers, it declares `void *alloca(size_t)`. The header includes `_ansi.h` and `sys/reent.h`.

## Control flow
There is no runtime control flow in the header. Preprocessor logic undefines any prior `alloca` macro and selects built-in or external function form based on `__GNUC__`.

## Dependencies
It depends on `size_t` visibility from `sys/reent.h` and compiler support for `__builtin_alloca` when using GCC.

## Integration points
Code needing temporary stack buffers includes this header or uses it through standard library headers. The external declaration path requires a target runtime implementation.

## Risks
Stack allocation size is unchecked and can overflow limited embedded stacks. Non-GCC builds depend on a real `alloca` symbol, which may not be portable.

## Test/build signals
Compile checks should cover GCC and non-GCC configurations. Runtime tests are usually limited to consumers because `alloca` lifetime is stack-frame scoped.
