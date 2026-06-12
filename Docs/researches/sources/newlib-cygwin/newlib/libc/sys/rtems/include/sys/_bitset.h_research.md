# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/_bitset.h

## Purpose
Defines private bitset storage sizing and word-layout macros used by public bitset and CPU-set headers. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 73 lines / 2594 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS__BITSET_H_`
- `_BITSET_BITS` = `(sizeof(long) * 8)`
- `__howmany(x, y)` = `(((x) + ((y) - 1)) / (y))`
- `__bitset_words(_s)` = `(__howmany(_s, _BITSET_BITS))`
- `__BITSET_DEFINE(_t, _s)` = `\`
- `__BITSET_DEFINE_VAR(_t)` = `__BITSET_DEFINE(_t, 1)`
- `BITSET_DEFINE(_t, _s)` = `__BITSET_DEFINE(_t, _s)`
- `BITSET_DEFINE_VAR(_t)` = `__BITSET_DEFINE_VAR(_t)`

Visible structures:
- `_t`
- `with`
- `and`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
The file has no C preprocessor include dependencies visible in the listed source.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
