# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/cpuset.h

## Purpose
Provides CPU affinity set manipulation macros and declarations layered on bitset helpers. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 231 lines / 6823 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS_CPUSET_H_`
- `_NCPUBITS` = `_BITSET_BITS`
- `_NCPUWORDS` = `__bitset_words(CPU_SETSIZE)`
- `CPUSETBUFSIZ` = `((2 + sizeof(long) * 2) * _NCPUWORDS)`
- `CPU_SETOF(n, p)` = `__BIT_SETOF(CPU_SETSIZE, n, p)`
- `CPU_ISFULLSET(p)` = `__BIT_ISFULLSET(CPU_SETSIZE, p)`
- `CPU_SUBSET(p, c)` = `__BIT_SUBSET(CPU_SETSIZE, p, c)`
- `CPU_OVERLAP(p, c)` = `__BIT_OVERLAP(CPU_SETSIZE, p, c)`
- `CPU_CLR_ATOMIC(n, p)` = `__BIT_CLR_ATOMIC(CPU_SETSIZE, n, p)`
- `CPU_SET_ATOMIC(n, p)` = `__BIT_SET_ATOMIC(CPU_SETSIZE, n, p)`
- `CPU_SET_ATOMIC_ACQ(n, p)` = `__BIT_SET_ATOMIC_ACQ(CPU_SETSIZE, n, p)`
- `CPU_AND_ATOMIC(n, p)` = `__BIT_AND_ATOMIC(CPU_SETSIZE, n, p)`
- `CPU_OR_ATOMIC(d, s)` = `__BIT_OR_ATOMIC(CPU_SETSIZE, d, s)`
- `CPU_COPY_STORE_REL(f, t)` = `__BIT_COPY_STORE_REL(CPU_SETSIZE, f, t)`
- ... plus 8 additional macro definitions.

Visible typedefs:
- `cpuset_t cpu_set_t`

Visible function declarations:
- `CPU_ALLOC`
- `__cpuset_alloc`
- `CPU_FREE`
- `CPU_ZERO_S`
- `CPU_ZERO`
- `CPU_FILL_S`
- `CPU_FILL`
- `CPU_SET_S`
- `CPU_SET`
- `CPU_CLR_S`
- `CPU_CLR`
- `CPU_ISSET_S`
- `__BIT_ISSET`
- `CPU_ISSET`
- ... plus 17 more visible entries in the file.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/cdefs.h>`, `<sys/_cpuset.h>`, `<sys/bitset.h>`, `<machine/_kernel_cpuset.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
