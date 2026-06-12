# Research: sources/valgrind/none/tests/track_std.c

## Purpose
Exercises standard fd redirection patterns that should not be reported as bad fd usage.

## Important APIs/Data Structures
`close`, `open`, `dup`, `write`, `strcpy`, and `strlen` are central.

## Control Flow
The program closes stdin and reopens `/dev/null` as fd 0, closes stdout and duplicates stderr into fd 1, then writes `hello world` through stdout if duplication produced fd 1.

## Dependencies
Depends on `/dev/null` and normal fd allocation order.

## Integration Points
Integrates with fd tracking by distinguishing legitimate stdio descriptor reassignment from leaks or stale uses.

## Risks
If the environment has unexpected fd allocation state, `dup(2)` may not return 1 and the write path is skipped.

## Test/Build Signals
Expected visible signal is `hello world` on stderr and no bad-fd diagnostics.
