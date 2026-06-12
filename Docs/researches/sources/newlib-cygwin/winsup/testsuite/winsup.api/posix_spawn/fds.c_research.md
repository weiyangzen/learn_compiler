# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/posix_spawn/fds.c

## Purpose
Tests `posix_spawn` file descriptor inheritance and file actions for open, dup2, close, and close-on-exec interactions.

## Important APIs/Data Structures
Important API calls and families: `posix_spawn_file_actions_addopen`, `posix_spawn_file_actions_adddup2`, `posix_spawn_file_actions_addclose`, `posix_spawn_file_actions_destroy`, `posix_spawn_file_actions_init`, `posix_spawn`, `waitpid`, `open`, `close`.
Key functions in this file: `handle_child`, `main`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
The parent builds spawn file actions or attributes, starts either itself in child-checking mode or a helper executable, waits for completion, and validates child status.
Filesystem state is deliberately created and mutated; expected errno values and cleanup order are part of the behavior under test.

## Dependencies
Local includes: `"test.h"`.
System includes: `<fcntl.h>`, `<limits.h>`, `<spawn.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Shares `posix_spawn/test.h`; several tests spawn `/proc/self/exe` or a companion helper to validate post-spawn state.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.
Spawn tests depend on exact errno/status propagation and on helper programs being built and found at expected paths.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
Spawn tests report file/line errors through `error_at_line` helpers and require child exit status zero except for expected-error probes.
