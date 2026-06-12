# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/creat03.c

## Purpose

This `creat(2)` test checks that a newly created regular file does not have the sticky/save-text bit set. It uses mode `0444` and inspects the descriptor with `fstat`.

## Important APIs/Data Structures

Key APIs are `creat`, `fstat`, `close`, `unlink`, `sprintf`, and LTP macros. `pfilname` stores a per-process path and `FMODE` is `0444`. `S_ISVTX` is the bit under test.

## Control Flow

`setup` enters a temporary directory and builds `./creat4.<pid>`. Each iteration calls `creat`, runs `fstat` on the returned descriptor, logs the mode, fails if `statbuf.st_mode & S_ISVTX` is nonzero, closes the descriptor, and unlinks the file.

## Dependencies

It depends on regular-file creation, `fstat`, sticky-bit definitions, and filesystem support for reporting mode bits.

## Integration Points

This covers a specific Cygwin mode-bit invariant for files created through `creat`, complementing broader creation and truncation tests.

## Risks

The test does not verify other mode bits. It stores `st_mode` in an `unsigned short`, which can truncate mode fields on some ABIs, though `S_ISVTX` is normally within range. Filesystem mode emulation can affect results.

## Test/Build Signals

Passing output includes an informational created mode and `save text bit cleared`. Any set sticky bit on a new file is a failure.
