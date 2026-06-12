# Research: sources/newlib-cygwin/newlib/libc/sys/amdgcn/include/sys/lock.h

## Purpose
Defines Newlib lock aliases, static lock initializers, and internal lock function prototypes for RTEMS. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 44 lines / 1277 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `__SYS_LOCK_H__`
- `__LOCK_INIT(CLASS,LOCK)` = `CLASS _LOCK_T LOCK = 0;`
- `__LOCK_INIT_RECURSIVE(CLASS,LOCK)` = `__LOCK_INIT(CLASS,LOCK)`
- `__lock_init(LOCK)` = `LOCK = 0`
- `__lock_init_recursive(LOCK)` = `LOCK = 0`
- `__lock_close(LOCK)` = `((void)0)`
- `__lock_close_recursive(LOCK)` = `((void) 0)`
- `__lock_acquire(LOCK)` = `__gcn_lock_acquire (&LOCK)`
- `__lock_acquire_recursive(LOCK)` = `\`
- `__lock_try_acquire(LOCK)` = `__gcn_try_lock_acquire (&LOCK)`
- `__lock_try_acquire_recursive(LOCK)` = `\`
- `__lock_release(LOCK)` = `__gcn_lock_release (&LOCK)`
- `__lock_release_recursive(LOCK)` = `\`

Visible typedefs:
- `unsigned int _LOCK_T`
- `unsigned int _LOCK_RECURSIVE_T`

Visible function declarations:
- `__gcn_try_lock_acquire`
- `__gcn_lock_acquire`
- `__gcn_lock_release`
- `__gcn_lock_try_acquire_recursive`
- `__gcn_lock_acquire_recursive`
- `__gcn_lock_release_recursive`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<newlib.h>`, `<_ansi.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
