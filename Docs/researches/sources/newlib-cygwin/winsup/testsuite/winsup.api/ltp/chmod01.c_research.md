# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/chmod01.c

## Purpose

This functional `chmod(2)` test changes a regular file through eight mode values and verifies via `stat` that the resulting permission and special bits match the requested mode.

## Important APIs/Data Structures

The `Modes` array contains `0`, `07`, `070`, `0700`, `0777`, `02777`, `04777`, and `06777`. The test uses `open`, `close`, `chmod`, `stat`, `umask`-sensitive mode bits, and LTP `TEST` macros. `TESTFILE` is created in a temporary directory.

## Control Flow

`setup` creates the temp directory and `testfile`. The main loop iterates over all mode values, calls `chmod(TESTFILE, mode)`, and in functional mode stats the file, masks out `S_IFREG`, and compares the remaining mode bits to the requested value.

## Dependencies

It depends on POSIX file mode semantics, `sys/stat.h`, `sys/fcntl.h`, and the LTP harness. No root/non-root restriction is enforced.

## Integration Points

The test validates Cygwin's chmod mode-bit application path, including setuid, setgid, and sticky bits on regular files.

## Risks

Filesystems that mask or ignore special bits may fail even when `chmod` returns success. The comparison removes only `S_IFREG`, so unrelated high mode bits could affect results. Process umask does not affect `chmod` itself but may affect initial setup expectations in unusual environments.

## Test/Build Signals

Passing requires each `chmod` call to return `0` and each subsequent `stat` mode to equal the requested mode after file-type masking.
