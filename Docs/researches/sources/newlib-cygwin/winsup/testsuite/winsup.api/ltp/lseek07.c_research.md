# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek07.c

## Purpose
This functional test verifies that seeking beyond end-of-file succeeds and that writing at the new offset extends the file with data placed at the requested position.

## Important APIs/Data Structures
The file uses `open`, `write`, `fstat`, `lseek`, `close`, `read`, and LTP macros. Important globals include `file_size`, `write_buf1="abcdefg"`, `write_buf2="ijk"`, `TEMP_FILE`, and `fildes`.

## Control Flow
Setup writes initial data to `tmp_file` and records its size with `fstat`. Each loop computes `offset = file_size + lc * strlen(write_buf2)`, seeks there with `SEEK_SET`, and verifies the returned offset. Functional mode writes `ijk`, closes and reopens the file, reads through the newly written range, verifies the initial bytes and verifies `write_buf2` at the target offset.

## Dependencies
Dependencies include sparse-file or file-extension semantics, `fstat`, read/write correctness, and LTP temporary directory cleanup.

## Integration Points
This tests Cygwin's file position and file growth behavior after seeking past EOF.

## Risks
The file grows across loop iterations, while `file_size` remains the setup-time size. That appears intentional for offset progression but makes long loops increasingly stateful.

## Test/Build Signals
Expected pass reports successful `lseek` functionality after writing beyond EOF. Build requires standard file APIs and LTP harness headers.
