# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/mmap08.c

## Purpose
This negative test verifies that `mmap()` fails with `EBADF` when the file descriptor argument is no longer valid.

## Important APIs/Data Structures
The file uses `getpagesize`, `calloc`, `memset`, `open`, `write`, `close`, `mmap`, `munmap`, and LTP errno macros. `exp_enos` lists `EBADF`. `fildes` intentionally remains set to a descriptor value after being closed.

## Control Flow
Setup creates a temporary file, writes data, frees the setup buffer, and closes `fildes`. Each loop calls `mmap(0, page_sz, PROT_WRITE, MAP_FILE|MAP_SHARED, fildes, 0)` with that closed descriptor. The test fails if mmap returns a valid address and unmaps it. It passes only when mmap returns `MAP_FAILED` and errno is `EBADF`.

## Dependencies
Dependencies include descriptor lifecycle validation in mmap, page-size setup, and LTP temporary directory cleanup.

## Integration Points
This verifies Cygwin rejects stale descriptors in the file-backed mmap path.

## Risks
Setup writes `strlen(tst_buff)` bytes after filling the calloc buffer with `A`; because the buffer has no explicit terminator inside the first page, `strlen` can scan beyond the allocation. Cleanup may attempt to close the already closed descriptor again because `fildes` is not reset.

## Test/Build Signals
Expected pass reports mmap failure for invalid fd with `errno == EBADF`. Build requires mmap APIs and LTP harness headers.
