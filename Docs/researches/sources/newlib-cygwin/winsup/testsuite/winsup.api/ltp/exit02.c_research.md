# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/exit02.c

## Purpose

This test checks that a child-created file contains the bytes written before child exit and that the parent can read them after waiting. The description says exit should flush and close files, though the child explicitly closes the descriptor before exiting.

## Important APIs/Data Structures

The test uses `fork`, `creat`, `write`, `close`, `exit`, `wait`, `open`, `read`, `memcmp`, `unlink`, and LTP macros. Buffers `wbuf` and `rbuf` are `BUFSIZ` arrays; `filen` is a per-process temp filename.

## Control Flow

Each loop initializes `wbuf` to `"abcd"`, forks, and has the child create/write/close the file before `exit(0)`. The parent waits, validates wait status with raw arithmetic, sleeps, opens the file, reads four bytes, compares them, closes, and unlinks.

## Dependencies

It depends on fork/wait, temp filesystem visibility between parent and child, regular-file write/read behavior, and LTP temp-directory cleanup.

## Integration Points

The test checks winsup's child file I/O visibility and process exit/wait behavior in one scenario.

## Risks

Because the child closes the file explicitly, it does not actually prove that `exit` closes or flushes an unclosed descriptor. `rval` persists across loop iterations. Raw wait-status decoding reduces portability.

## Test/Build Signals

Passing output means the parent saw exit status zero and read the exact bytes written by the child. Failures can come from wait status propagation, file visibility, or I/O content mismatch.
