# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/munmap02.c

## Purpose
Checks that `munmap()` can unmap a subrange of an existing file-backed mapping and that the unmapped subrange is no longer accessible.

## Important APIs/Data Structures
Uses LTP macros `TEST()`, `TEST_LOOPING()`, `STD_FUNCTIONAL_TEST`, `TEST_PAUSE`, and result helpers. Globals `page_sz`, `addr`, `fildes`, and `map_len` describe the three-page mapping and the adjusted address used for the partial unmap.

## Control Flow
`main()` parses options, calls `setup()`, invokes `munmap(addr, map_len)`, and tries to write through `addr` unless functional testing is disabled. `setup()` creates a temporary file, sizes it, maps it, then advances `addr` by one page and shortens the length so only part of the original mapping is unmapped. The `SIGSEGV` handler converts the expected fault into a pass result.

## Dependencies
Depends on `getpagesize`, `open`, `lseek`, `write`, `mmap`, `munmap`, signal handling, and LTP harness cleanup.

## Integration Points
This is a focused mmap/munmap regression in the winsup API LTP set, tied to the same temporary-directory and result-reporting conventions as other tests in this directory.

## Risks
Partial unmap semantics are page-granular, so the setup must keep the adjusted address and length page-aligned. The handler-based pass path can be sensitive to signal disposition changes in the harness or runtime.

## Test/Build Signals
Passing behavior is zero from `munmap()` and a caught `SIGSEGV` when dereferencing the unmapped subrange. Compilation signals include availability of `MAP_FILE`, `MAP_SHARED`, `PROT_READ`, and `PROT_WRITE`.
