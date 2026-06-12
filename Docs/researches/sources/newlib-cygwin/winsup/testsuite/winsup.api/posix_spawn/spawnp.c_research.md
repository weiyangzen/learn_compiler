# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/posix_spawn/spawnp.c

## Purpose
Verifies `posix_spawnp` can resolve a program through search semantics even when the child environment is empty.

## Important APIs/Data Structures
Important API calls and families: `posix_spawnp`, `waitpid`.
Key functions in this file: `main`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
Where process control is used, the parent starts a child, the child performs a narrow action or exits with a code, and the parent reaps it to determine pass/fail.
The parent builds spawn file actions or attributes, starts either itself in child-checking mode or a helper executable, waits for completion, and validates child status.

## Dependencies
Local includes: `"test.h"`.
System includes: `<spawn.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Shares `posix_spawn/test.h`; several tests spawn `/proc/self/exe` or a companion helper to validate post-spawn state.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.
Spawn tests depend on exact errno/status propagation and on helper programs being built and found at expected paths.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
Spawn tests report file/line errors through `error_at_line` helpers and require child exit status zero except for expected-error probes.
