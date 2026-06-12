# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/mmap06.c

## Purpose
This negative test verifies that a write-only file descriptor cannot be used for a shared `PROT_READ` mapping and that `mmap` fails with `EACCES`.

## Important APIs/Data Structures
The test uses `getpagesize`, `calloc`, `memset`, `open`, `write`, `mmap`, `munmap`, and LTP errno macros. `exp_enos` lists `EACCES`. `fildes` remains open with `O_WRONLY`.

## Control Flow
Setup creates a temporary one-page file and writes known data through a write-only descriptor. Each loop calls `mmap(0, page_sz, PROT_READ, MAP_FILE|MAP_SHARED, fildes, 0)` and captures `errno` in `TEST_ERRNO`. The test fails if mmap succeeds, unmapping the unexpected mapping. It passes only when `MAP_FAILED` is returned with `EACCES`.

## Dependencies
Dependencies include mmap access checks against file descriptor mode and LTP errno reporting. The test also needs page-size and temporary directory support.

## Integration Points
This validates Cygwin's permission enforcement between descriptor access mode and requested mapping protections.

## Risks
Different systems may allow some private mappings from write-only descriptors differently, but this shared read mapping expects denial. The test stores errno manually rather than through the `TEST` macro.

## Test/Build Signals
Expected pass reports that mmap failed because the fd does not allow desired access, with `errno == EACCES`. Build requires mmap constants and LTP headers.
