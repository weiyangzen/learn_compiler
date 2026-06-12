# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/bitset.h

## Purpose
Provides public bitset manipulation macros layered on the private bitset representation. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 366 lines / 12049 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS_BITSET_H_`
- `__constexpr_cond(expr)` = `(__builtin_constant_p((expr)) && (expr))`
- `__bitset_mask(_s, n)` = `\`
- `__bitset_word(_s, n)` = `\`
- `__BIT_CLR(_s, n, p)` = `\`
- `__BIT_COPY(_s, f, t)` = `(void)(*(t) = *(f))`
- `__BIT_ISSET(_s, n, p)` = `\`
- `__BIT_SET(_s, n, p)` = `\`
- `__BIT_ZERO(_s, p)` = `do {						\`
- `__BIT_FILL(_s, p)` = `do {						\`
- `__BIT_SETOF(_s, n, p)` = `do {					\`
- `__BIT_EMPTY(_s, p)` = `__extension__ ({				\`
- `__BIT_ISFULLSET(_s, p)` = `__extension__ ({				\`
- `__BIT_SUBSET(_s, p, c)` = `__extension__ ({				\`
- ... plus 70 additional macro definitions.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/_types.h>`, `<machine/_bitcount.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
