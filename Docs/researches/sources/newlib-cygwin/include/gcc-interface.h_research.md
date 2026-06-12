# Research: sources/newlib-cygwin/include/gcc-interface.h

## Purpose
Declares the generic base interface shared by GCC front ends exposed to GDB. It provides opaque handles and vtable operations for configuring and running a compilation.

## Important APIs/Data Structures
`gcc_type`, `gcc_decl`, and `gcc_address` are opaque 64-bit values crossing the interface. `enum gcc_base_api_version` currently exposes `GCC_FE_VERSION_0`. `struct gcc_base_vtable` contains `version`, `set_arguments`, `set_source_file`, `set_print_callback`, `compile`, and `destroy`. `struct gcc_base_context` holds the vtable pointer. `GCC_FE_WRAPPER_FUNCTION` names the generated wrapper function.

## Control Flow
Consumers acquire a front-end-specific context containing this base, set compiler arguments, set a source file, optionally set diagnostics callback, invoke `compile`, then destroy the context.

## Dependencies
No project headers are included. The interface is deliberately C/C++ compatible and uses plain scalar types.

## Integration Points
Used by `gcc-c-interface.h` and any other language-specific front-end interface. GDB calls these methods after constructing source for inferior expression compilation.

## Risks
Opaque handle sizes and vtable layout are ABI. `set_arguments` returns a malloc-owned error string on failure, so callers must free it correctly. Source-file lifetime must extend through compilation.

## Test/Build Signals
Signals include shared-library ABI tests, C/C++ inclusion tests, GDB compile command tests, diagnostics callback tests, and cleanup tests that verify `destroy` releases front-end contexts.
