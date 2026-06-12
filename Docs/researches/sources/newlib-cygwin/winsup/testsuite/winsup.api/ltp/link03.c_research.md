# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/link03.c

## Purpose
This test creates multiple hard links to one file and verifies that all link counts agree. It also supports a test-specific `-N` option to control how many links are created.

## Important APIs/Data Structures
The key APIs are `link`, `stat`, `unlink`, `open`, `close`, `parse_opts`, and the LTP result macros. The main globals are `Fname`, `Basename`, `Nlinks`, `Nflag`, `Nlinkarg`, and `options[]` with the `N:` option descriptor.

## Control Flow
After parsing standard and `-N` options, setup creates a temporary source file named with `BASENAME` and the process ID. Each iteration chooses a link count from `-N` or from a loop-derived range of 10 to 99. It creates links named from `Basename`, fails immediately on any `link` error, then stats the source and every link to ensure `st_nlink` values are equal and greater than one. All generated links are unlinked before the next iteration.

## Dependencies
The test depends on hard-link support, consistent `stat` link counts, and LTP option parsing. It includes fcntl, stat, errno, string, and signal headers.

## Integration Points
Within the winsup testsuite, this stresses repeated hard-link creation and metadata consistency for Cygwin filesystem backends.

## Risks
The `-N` path warns but does not prevent values above 1000, so filesystems with link limits may fail. Cleanup warnings name `Fname` even when unlinking link names, which can obscure diagnostics.

## Test/Build Signals
Expected pass reports link counts matching across all generated hard links. Build requires LTP harness option support and filesystem hard-link capability.
