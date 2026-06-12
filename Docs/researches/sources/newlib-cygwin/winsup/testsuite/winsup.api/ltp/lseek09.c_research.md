# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek09.c

## Purpose
This functional test verifies `SEEK_CUR` behavior by moving one byte forward from a pre-positioned descriptor and reading expected data from the new offset.

## Important APIs/Data Structures
The file uses `open`, `write`, `fstat`, `lseek`, `read`, `memcmp`, `close`, and LTP macros. Setup writes `abcdefg`, records `file_size`, and positions the descriptor at offset `2`.

## Control Flow
Each iteration calls `TEST(lseek(fildes, 1, SEEK_CUR))`. Functional mode expects the returned offset to be `3`, then reads `file_size - 3` bytes and compares the first four bytes with `defg`. After each iteration it resets the file position to offset `2` so the next `SEEK_CUR` test starts from the same state.

## Dependencies
Dependencies include regular-file seek/read semantics and LTP temporary directory handling. It also depends on deterministic byte content in the temporary file.

## Integration Points
This validates Cygwin's current-position accounting for `lseek`, especially after a previous absolute seek.

## Risks
The failure message says "expected 4" even though the code expects `3`. That diagnostic mismatch could slow investigation of a real failure.

## Test/Build Signals
Expected pass reports successful `lseek` functionality and correct readback of `defg`. Build requires POSIX file APIs and LTP harness support.
