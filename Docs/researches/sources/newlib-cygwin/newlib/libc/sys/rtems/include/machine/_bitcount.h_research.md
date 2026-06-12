# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/machine/_bitcount.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 91 lines / 3290 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_MACHINE__BITCOUNT_H`
- `__bitcount64(x)` = `__builtin_popcountll((__uint64_t)(x))`
- `__bitcount32(x)` = `__builtin_popcountl((__uint32_t)(x))`
- `__bitcount16(x)` = `__builtin_popcount((__uint16_t)(x))`
- `__bitcountl(x)` = `__builtin_popcountl((unsigned long)(x))`
- `__bitcount(x)` = `__builtin_popcount((unsigned int)(x))`
- `__bitcountl(x)` = `__bitcount64((unsigned long)(x))`
- `__bitcountl(x)` = `__bitcount32((unsigned long)(x))`
- `__bitcount(x)` = `__bitcount64((unsigned int)(x))`
- `__bitcount(x)` = `__bitcount32((unsigned int)(x))`

Visible function declarations:
- `__bitcount16`
- `__bitcount32`
- `__bitcount64`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
The file has no C preprocessor include dependencies visible in the listed source.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
