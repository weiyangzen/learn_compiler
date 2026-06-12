# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/lseek01.c

## Purpose
This Phase I test exercises successful `lseek(2)` calls with `SEEK_SET`, `SEEK_CUR`, and `SEEK_END` on a regular file descriptor.

## Important APIs/Data Structures
The test uses `open`, `close`, `lseek`, and LTP macros. The main globals are `Fname`, `Fd`, and `Whence[] = {SEEK_SET, SEEK_CUR, SEEK_END, -1}`. `TST_TOTAL=3` corresponds to the three whence values.

## Control Flow
Setup creates a temporary file and keeps it open read-write. Each loop computes an offset from the loop counter, then calls `TEST(lseek(Fd, offset, Whence[ind]))` for each valid whence entry. A `-1` return fails; otherwise functional mode reports success without deeper content verification.

## Dependencies
The file depends on a filesystem that supports regular-file seeks and on LTP's temporary directory and loop controls. It includes fcntl, errno, string, and signal headers.

## Integration Points
This is a smoke test for Cygwin's file-position handling across the three standard `lseek` modes.

## Risks
Because no data is written to the file, `SEEK_END` behavior on an empty file is only lightly exercised. Functional mode does not assert the returned offset against an expected value.

## Test/Build Signals
Expected output is three passes per iteration when `lseek` does not fail. Build requires LTP harness headers and POSIX file APIs.
