# Research: sources/newlib-cygwin/newlib/libc/posix/collate.h

## Purpose
`collate.h` defines the shared data structures, constants, globals, and helper prototypes for Newlib's POSIX collation support.

## Important APIs/data structures
The header defines `STR_LEN`, `TABLE_SIZE`, and `COLLATE_VERSION`. It declares `struct __collate_st_char_pri` with primary and secondary priorities and `struct __collate_st_chain_pri` with a collating string plus priorities. It declares global collation tables and helper functions `__collate_strdup`, `__collate_substitute`, `__collate_load_tables`, `__collate_lookup`, and `__collate_range_cmp`.

## Control flow
There is no runtime control flow. Compile-time behavior is limited to the include guard, C declaration wrappers, and optional `COLLATE_DEBUG` prototype for `__collate_print_tables`.

## Dependencies
The header includes `<sys/cdefs.h>`, `<sys/types.h>`, and `<limits.h>` for declaration macros, `u_char`, and `UCHAR_MAX`.

## Integration points
`collate.c` defines the globals and most helpers. `collcmp.c`, `fnmatch.c`, `glob.c`, and regex compilation use the declarations to apply locale-sensitive range and collation behavior.

## Risks
Changing table sizes, version strings, or struct layout breaks binary compatibility with locale `LC_COLLATE` files. The fixed `STR_LEN` and `TABLE_SIZE` limits constrain supported collating elements and chains.

## Test/build signals
Build signals include consistent declarations across all POSIX consumers and no duplicate definitions. Locale tests should verify that files generated for `COLLATE_VERSION` load correctly and that range comparison changes when collation tables are active.
