# Research: sources/newlib-cygwin/include/gcc-c-fe.def

## Purpose
Defines the method list for the GCC C front-end interface used by GDB. It is included with different `GCC_METHOD*` macro definitions to generate a C vtable or related declarations.

## Important APIs/Data Structures
The file lists front-end operations: declaration creation and binding, tag binding, pointer/record/union/enum/function/integer/float/void/bool/array/VLA/qualified/complex/vector type construction, adding fields and enum constants, finishing aggregate/enum types, creating constants, and reporting an error type.

## Control Flow
The file has no standalone control flow. Its inclusion site defines `GCC_METHOD0` through `GCC_METHOD7`; each macro invocation expands into function-pointer fields or other generated interface material.

## Dependencies
Requires inclusion from a context that defines `gcc_type`, `gcc_decl`, `gcc_address`, `struct gcc_type_array`, `enum gcc_c_symbol_kind`, and `enum gcc_qualifiers`.

## Integration Points
Included by `gcc-c-interface.h` inside `struct gcc_c_fe_vtable`. Implemented by `libcc1.so` and called by GDB when compiling expressions with GCC’s C front end.

## Risks
Changing method order or signatures is ABI-sensitive. Because it is macro-expanded, missing or mismatched `GCC_METHOD*` definitions produce confusing compile errors.

## Test/Build Signals
Signals include successful C and C++ compilation of `gcc-c-interface.h`, ABI compatibility tests for `libcc1.so`, and GDB expression-compilation tests that exercise symbol/type construction.
