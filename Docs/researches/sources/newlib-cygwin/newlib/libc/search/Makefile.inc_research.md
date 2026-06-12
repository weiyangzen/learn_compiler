# Research: sources/newlib-cygwin/newlib/libc/search/Makefile.inc

## Purpose
Selects libc search, hash database, hash table, tree, binary-search, and qsort sources according to EL/IX levels.

## Important APIs/Data Structures
`libc_a_SOURCES`, EL/IX conditionals, base sources, EL/IX level 2 hash/tree sources, EL/IX level 4 qsort_r variants, and `LIBC_CHEWOUT_FILES`.

## Control Flow
The fragment always includes `bsearch.c`, public/private DB headers, `ndbm.c`, `page.h`, and `qsort.c`; adds the Berkeley hash implementation, hsearch, and tree routines above EL/IX level 1; and adds BSD/GNU `qsort_r` wrappers only above EL/IX level 3.

## Dependencies
Newlib make infrastructure, EL/IX configuration, and documentation chew tooling.

## Integration Points
Controls availability of search-related libc APIs and the hash DB backend used by `ndbm.c`.

## Risks
Header files are included in `libc_a_SOURCES`, so build tooling must tolerate non-C entries. API availability changes with EL/IX level and can surprise tests that assume full POSIX/search support.

## Test/Build Signals
Build matrix should verify EL/IX levels 1 through 4, plus generated docs for `bsearch`, `qsort`, and `qsort_r`.
