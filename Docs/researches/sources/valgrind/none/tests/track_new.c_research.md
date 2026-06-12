# Research: sources/valgrind/none/tests/track_new.c

## Purpose
Tests detection of using an old fd variable after the same numeric descriptor has been reused for a different file.

## Important APIs/Data Structures
`open`, `close`, `write`, and file mode constants are the relevant APIs.

## Control Flow
The program opens `foobar.txt`, closes that fd, opens `foobad.txt`, then writes using the stale `oldfd` variable, which may now numerically refer to the new file, and closes the new fd.

## Dependencies
Depends on writable current directory and POSIX open/close descriptor reuse.

## Integration Points
Integrates with Valgrind fd tracking for stale descriptor identity rather than merely numeric validity.

## Risks
The behavior relies on the second open reusing the same fd number. Existing open descriptors in the harness could affect that assumption.

## Test/Build Signals
Expected signal is a fd-tracking warning about using a descriptor after close/reuse.
