# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/posix_spawn/errors.c

## Purpose
Tests `posix_spawn` error-code reporting for missing names, non-executable files, invalid formats, path component errors, and chdir-file-action failures.

## Important APIs/Data Structures
Important API calls and families: `posix_spawn_file_actions_addchdir_np`, `posix_spawn_file_actions_destroy`, `posix_spawn_file_actions_init`, `posix_spawn`, `unlink`, `write`, `close`, `chmod`, `mkstemp`, `atexit`.
Key functions in this file: `cleanup_tmpfile`, `main`.
Notable file-scope state: `static char tmppath[] = "pspawn.XXXXXX"`, `static const char exit0[] = "exit 0\n"`.

## Control Flow
`main` drives the scenario: it prepares local state, invokes the target API sequence, checks return values, and exits nonzero on failure.
The parent builds spawn file actions or attributes, starts either itself in child-checking mode or a helper executable, waits for completion, and validates child status.
Filesystem state is deliberately created and mutated; expected errno values and cleanup order are part of the behavior under test.

## Dependencies
Local includes: `"test.h"`.
System includes: `<spawn.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/stat.h>`, `<unistd.h>`.

## Integration Points
Integrates with local testsuite headers for assertions, result reporting, option parsing, temporary directories, or failure exits.
Shares `posix_spawn/test.h`; several tests spawn `/proc/self/exe` or a companion helper to validate post-spawn state.

## Risks
Process tests must reap every child and avoid leaking child processes when an assertion or early failure path fires.
Spawn tests depend on exact errno/status propagation and on helper programs being built and found at expected paths.
Permission tests can vary for privileged users or filesystems with unusual permission mapping.

## Test/Build Signals
Spawn tests report file/line errors through `error_at_line` helpers and require child exit status zero except for expected-error probes.
