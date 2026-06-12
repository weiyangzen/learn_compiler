# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/_cpuset.h

## Purpose
Defines the private CPU-set type in terms of the RTEMS bitset representation. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 60 lines / 1947 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS__CPUSET_H_`
- `CPU_MAXSIZE` = `256`
- `CPU_SETSIZE` = `__LONG_WIDTH__`
- `CPU_SETSIZE` = `32`

Visible typedefs:
- `struct _cpuset cpuset_t`

Visible structures:
- `_cpuset`

Visible function declarations:
- `__cpuset_alloc`
- `__cpuset_free`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/_bitset.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
