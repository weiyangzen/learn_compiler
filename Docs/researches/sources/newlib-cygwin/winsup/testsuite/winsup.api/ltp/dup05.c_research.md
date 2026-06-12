# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/dup05.c

## Purpose

This `dup(2)` test verifies that a descriptor opened on a named pipe/FIFO can be duplicated successfully.

## Important APIs/Data Structures

Important APIs are `mkfifo`, `open`, `dup`, `close`, `TEST`, and LTP cleanup helpers. `Fname` is `dupfile`; `Fd` stores the FIFO descriptor opened with `O_RDWR`.

## Control Flow

`setup` creates a temporary directory, creates the FIFO with mode `0777`, opens it read/write to avoid blocking on a single endpoint, and stores the descriptor. Each loop duplicates `Fd`, reports success on a non-negative return, and closes the duplicate.

## Dependencies

It depends on filesystem FIFO support, nonblocking behavior of `O_RDWR` on FIFOs in the target runtime, and descriptor duplication.

## Integration Points

This validates Cygwin descriptor handling for named pipe objects through the generic `dup` API.

## Risks

The test does not exercise actual FIFO data transfer through the duplicate. The diagnostic says `mkfifo(..., 0700)` while the call uses `0777`. Filesystems without FIFO support will fail during setup.

## Test/Build Signals

Passing output is a valid duplicate descriptor for the FIFO. Setup failure at `mkfifo` or `open` indicates environment support gaps rather than `dup` failure.
