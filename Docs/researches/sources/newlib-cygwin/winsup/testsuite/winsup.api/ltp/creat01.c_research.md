# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/creat01.c

## Purpose

This functional `creat(2)` test checks two behaviors: a newly created file can be written through the returned descriptor, and creating an existing file truncates it to zero bytes.

## Important APIs/Data Structures

`struct test_case_t` stores filename, mode, and a function pointer for functional verification. `functest1` writes one byte; `functest2` uses `stat` to check file size. Modes are `0644` and `0444`.

## Control Flow

`setup` rejects root, clears umask, enters a temp directory, and prepares a unique filename. The loop calls `creat` for each case, invokes the associated functional test when enabled, and closes the returned descriptor.

## Dependencies

It depends on non-root execution, regular-file creation, truncation semantics, `stat`, `write`, and LTP temp-directory cleanup.

## Integration Points

The test exercises Cygwin's `creat` implementation as both an open-for-write operation and an existing-file truncation operation.

## Risks

Root is rejected, although the covered behaviors are not inherently root-only. If functional testing is disabled, truncation is not checked. The second case uses mode `0444`, but the write check occurs only in the first case.

## Test/Build Signals

Passing output confirms a successful write after the first `creat` and `st_size == 0` after the second. Failure points to descriptor mode, creation, or truncation regressions.
