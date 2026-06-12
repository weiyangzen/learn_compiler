# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/machine/_threads.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 54 lines / 1907 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_MACHINE__THREADS_H_`
- `ONCE_FLAG_INIT` = `{ 0 }`
- `TSS_DTOR_ITERATIONS` = `4`

Visible typedefs:
- `struct _Condition_Control cnd_t`
- `struct _Mutex_recursive_Control mtx_t`
- `__uint32_t thrd_t`
- `__uint32_t tss_t`

Visible structures:
- `_Condition_Control`
- `_Mutex_recursive_Control`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<machine/_default_types.h>`, `<sys/lock.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
