# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/bits/fenv.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/bits/fenv.h` defines floating-point exception masks, rounding-mode constants, and `fenv_t`/`fexcept_t` storage for the architecture. The file has 76 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `FE_INEXACT`, `FE_UNDERFLOW`, `FE_OVERFLOW`, `FE_DIVBYZERO`, `FE_INVALID`, `FE_ALL_EXCEPT`, `FE_TONEAREST`, `FE_TOWARDZERO`, `FE_UPWARD`, `FE_DOWNWARD`, `FE_DFL_ENV. Important data structures and typedefs include typedef unsigned int fexcept_t;`, `typedef struct`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is metag`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
