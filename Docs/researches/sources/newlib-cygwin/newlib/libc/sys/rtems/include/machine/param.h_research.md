# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/machine/param.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 89 lines / 2948 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_MACHINE_PARAM_H_`
- `MAXCPU` = `32`
- `MAXMEMDOM` = `1`
- `ALIGNBYTES` = `_ALIGNBYTES`
- `ALIGN(p)` = `_ALIGN(p)`
- `ALIGNED_POINTER(p, t)` = `((((unsigned long)(p)) & (sizeof(t) - 1)) == 0)`
- `CACHE_LINE_SHIFT` = `6`
- `CACHE_LINE_SIZE` = `(1 << CACHE_LINE_SHIFT)`
- `PAGE_SHIFT` = `12`
- `PAGE_SIZE` = `(1 << PAGE_SHIFT)	/* Page size */`
- `PAGE_MASK` = `(PAGE_SIZE - 1)`
- `MAXPAGESIZES` = `1		/* maximum number of supported page sizes */`
- `round_page(x)` = `(((unsigned long)(x) + PAGE_MASK) & ~PAGE_MASK)`
- `trunc_page(x)` = `((unsigned long)(x) & ~PAGE_MASK)`
- ... plus 3 additional macro definitions.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<machine/_align.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
