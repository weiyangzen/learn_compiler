# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek04.c

## Purpose
This negative test verifies that seeking on a FIFO fails with `ESPIPE`.

## Important APIs/Data Structures
The file uses `mkfifo`, `open`, `lseek`, `close`, and LTP macros. Globals are `Fname` for the FIFO path and `Fd` for the open FIFO descriptor.

## Control Flow
Setup creates a temporary directory, creates a FIFO named with the process ID, and opens it read-write. The loop calls `TEST(lseek(Fd, 1, SEEK_SET))`. Functional mode passes only when the call returns `-1` with `TEST_ERRNO == ESPIPE`; any success or different errno fails.

## Dependencies
Dependencies are POSIX FIFO support, `lseek` stream error behavior, and LTP temp-directory cleanup. The test includes stat and fcntl headers.

## Integration Points
This validates Cygwin's handling of nonseekable FIFO descriptors through the regular `lseek` API.

## Risks
The failure message for a wrong errno prints `EINVAL` as the expected numeric argument even though the text expects `ESPIPE`, so diagnostics are slightly misleading.

## Test/Build Signals
Expected pass reports `lseek(fifofd, 1, SEEK_SET)` failed with `ESPIPE`. Build requires FIFO creation support.
