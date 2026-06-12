# Research: sources/newlib-cygwin/include/gcc-c-interface.h

## Purpose
Defines the C-specific GCC front-end API used by GDB to drive `libcc1.so` for expression compilation. It extends the generic GCC/GDB base context with C language type and symbol operations.

## Important APIs/Data Structures
Exports `struct gcc_c_context`, `enum gcc_c_api_version`, qualifiers, C symbol kinds, oracle request kinds, callback typedefs for symbol binding and address lookup, `struct gcc_type_array`, and `struct gcc_c_fe_vtable`. The vtable includes `set_callbacks` plus methods generated from `gcc-c-fe.def`. Macros name the shared library (`GCC_C_FE_LIBCC`) and initialization symbol (`GCC_C_FE_CONTEXT`).

## Control Flow
GDB obtains a `gcc_c_context` through `gcc_c_fe_context_function`, sets callbacks, lazily answers GCC symbol requests through oracle callbacks, constructs declarations/types through vtable methods, then uses base API compilation.

## Dependencies
Includes `gcc-interface.h` and `gcc-c-fe.def`. It must remain valid C and C++.

## Integration Points
Integrated between GDB and GCC’s C front-end plugin/shared library. The base context field links it to generic argument/source/compile operations.

## Risks
This is a binary interface; field order, method signatures, version values, and exported symbol names must stay compatible. Callback lifetime and datum ownership are caller-managed.

## Test/Build Signals
Signals include building both GDB and `libcc1.so`, loading the shared library by the declared symbol, and GDB compile-expression tests that resolve variables, tags, labels, and built-ins.
