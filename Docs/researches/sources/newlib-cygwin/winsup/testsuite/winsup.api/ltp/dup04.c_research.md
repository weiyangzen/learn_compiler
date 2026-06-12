# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/dup04.c

## Purpose

This `dup(2)` test verifies that both read and write ends of an anonymous pipe can be duplicated successfully.

## Important APIs/Data Structures

`Fd[2]` stores pipe descriptors. The test uses `pipe`, `dup`, `close`, `TEST`, `TEST_EXP_ENOS`, and LTP temp-directory cleanup.

## Control Flow

`setup` initializes descriptor state, enters a temp directory, and creates the pipe. Each loop duplicates `Fd[0]`, reports success or failure, closes the duplicate, then repeats the same process for `Fd[1]`.

## Dependencies

It depends on pipe support, descriptor duplication for non-file handles, and close behavior. The temp directory is not central to the pipe operation but is part of harness convention.

## Integration Points

The test targets Cygwin's pipe descriptor table integration, ensuring pipe endpoints participate in normal `dup` handling.

## Risks

It does not verify that duplicated pipe endpoints actually read or write correctly. Cleanup closes original descriptors and may report warnings if prior state was corrupted. `exp_enos` contains zeros because success is expected.

## Test/Build Signals

Passing output is a valid duplicate descriptor for both pipe ends. Failures isolate descriptor duplication problems for pipe handles rather than regular files.
