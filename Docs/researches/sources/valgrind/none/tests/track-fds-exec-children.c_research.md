# Research: sources/valgrind/none/tests/track-fds-exec-children.c

## Purpose
Checks file-descriptor tracking across fork/exec children by running `true` in a child and waiting for it.

## Important APIs/Data Structures
`fork`, `execlp`, and `wait` are the key APIs.

## Control Flow
`main` forks; the child replaces itself with `true`; the parent waits for completion and exits.

## Dependencies
Depends on a `true` executable in PATH and fork/exec support.

## Integration Points
Integrates with Valgrind `--track-fds` behavior for execed children.

## Risks
The child does not report `execlp` failure and falls through to wait only in the parent path, so an exec failure could be underdiagnosed.

## Test/Build Signals
Harness signal is absence of unexpected fd leak reports across the child exec.
