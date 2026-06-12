# Research: sources/uclibc-ng/include/printf.h

## Purpose

`printf.h` exposes GNU/glibc-compatible printf extension metadata and format parsing support, adapted for uClibc-ng's stdio internals.

## Important APIs and Data Structures

The primary structure is `struct printf_info`, `carrying precision`, `width`, `specifier`, `flag bits`, `and padding character. User builds see endian-dependent bitfields; _LIBC builds use a uint32_t _flags plus PRINT_INFO_* bit helpers. Optional custom printf support defines printf_function`, `printf_arginfo_function`, `and register_printf_function. parse_printf_format and PA_*/PA_FLAG_*` codes describe parsed argument types.

## Control Flow

Runtime control flow is in libc formatting code and optional registered handlers. Header-level flow selects wchar/int fields, public bitfields versus internal bit masks, and custom printf declarations based on feature macros.

## Dependencies

Dependencies include `<features.h>`, `<stdio.h> for FILE`, `<stddef.h> for size_t/wchar_t`, `and <endian.h>` for bitfield layout selection.

## Integration Points

It integrates with `printf` implementation code, custom format specifier users when enabled, and tools that pre-parse format strings for argument checking.

## Risks

Risks are explicitly called out by the header: the public bitfield layout assumes GCC and byte order behavior and may fail with packing options. The `PA_FLAG_*` values intentionally differ from glibc, which can affect code that hard-codes them.

## Test and Build Signals

Signals include compiling on both little- and big-endian targets, exercising `parse_printf_format`, and running printf extension tests when `__UCLIBC_HAS_GLIBC_CUSTOM_PRINTF__` is enabled.
