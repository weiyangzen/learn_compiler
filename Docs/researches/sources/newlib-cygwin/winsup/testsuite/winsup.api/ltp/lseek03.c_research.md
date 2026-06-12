# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek03.c

## Purpose
This negative test checks that invalid `whence` values passed to `lseek(2)` fail with `EINVAL`.

## Important APIs/Data Structures
The test uses `lseek`, `open`, `close`, `signal`, and LTP macros. `Whences[]` contains `5`, `-1`, and `7`. `Rec_sigsys` records `SIGSYS` delivery on SGI systems; Linux and Cygwin paths only require `EINVAL`.

## Control Flow
Setup creates and opens a temporary file. The main loop iterates over invalid whence values, resets `Rec_sigsys`, then calls `TEST(lseek(fd, 1, whence))`. A successful return fails the test. Functional mode checks `TEST_ERRNO == EINVAL`; SGI builds additionally require a recorded `SIGSYS`.

## Dependencies
Dependencies include POSIX file APIs, signal handling, and LTP test helpers. The Cygwin path is explicitly included in the Linux-style `EINVAL` branch.

## Integration Points
This validates Cygwin's `lseek` argument validation and errno mapping for unsupported whence constants.

## Risks
The source sets `TST_TOTAL` at runtime from the array size despite an initial static value. The SGI-specific `SIGSYS` behavior is not relevant to Cygwin but remains in the source.

## Test/Build Signals
Expected Cygwin pass is three failures with `errno == EINVAL`. Build requires the LTP harness and standard file/signal headers.
