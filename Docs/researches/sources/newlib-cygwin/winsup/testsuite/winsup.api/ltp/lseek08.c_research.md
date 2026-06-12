# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek08.c

## Purpose
This functional test verifies that `lseek(fd, 0, SEEK_END)` positions the descriptor at end-of-file and returns the file size.

## Important APIs/Data Structures
The file uses `open`, `write`, `fstat`, `lseek`, `read`, `close`, and LTP macros. `file_size` is captured from `fstat`; `TEMP_FILE` contains `abcdefg\n` written during setup.

## Control Flow
Setup creates a temporary file, writes known data, and records its size. Each loop calls `TEST(lseek(fildes, 0, SEEK_END))`. Functional mode checks that `TEST_RETURN` equals `file_size`, then attempts a one-byte read from EOF and passes when no data is read.

## Dependencies
Dependencies are regular-file EOF semantics, `fstat`, and LTP harness helpers. The test relies on `read` returning zero at EOF rather than a positive byte count.

## Integration Points
This validates Cygwin's `SEEK_END` handling and EOF read behavior on regular files.

## Risks
The comments say read should fail with `-1`, but the implementation treats any nonpositive read as pass. This reflects actual POSIX EOF behavior but makes comments misleading.

## Test/Build Signals
Expected pass reports successful `lseek` functionality on `tmp_file`. Build requires standard file and stat APIs.
