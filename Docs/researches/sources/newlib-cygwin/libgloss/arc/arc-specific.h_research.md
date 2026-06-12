# Research: sources/newlib-cygwin/libgloss/arc/arc-specific.h

## Purpose

`arc-specific.h` centralizes compiler-specific accessors for ARC auxiliary registers.

## Important APIs and Data Structures

The exported macros are `read_aux_reg(r)` and `write_aux_reg(v, r)`. They map to MetaWare intrinsics `_lr`/`_sr` under `__CCAC__` and GCC builtins `__builtin_arc_lr`/`__builtin_arc_sr` under `__GNUC__`.

## Control Flow

Including code calls the abstract macros. The preprocessor selects the compiler implementation or emits an error for unsupported compilers.

## Dependencies

It depends on compiler predefined macros and the availability of ARC auxiliary-register intrinsics.

## Integration Points

This header is used by timer code, UART drivers, and board setup files that need hardware register access without duplicating compiler conditionals.

## Risks

The argument order differs between low-level intrinsics, so preserving the macro contract is important. Unsupported compilers fail at preprocessing time.

## Test and Build Signals

Build signals are successful compilation under GCC or MetaWare. Runtime signals are correct reads and writes to timer, UART, and status auxiliary registers.
