# Research: sources/valgrind/none/tests/solaris/posix_spawn.c

## Purpose
Checks that a failed `posix_spawn` file action propagates an error back to the parent on Solaris.

## Important APIs/Data Structures
`posix_spawn_file_actions_t`, `posix_spawn_file_actions_init`, `posix_spawn_file_actions_adddup2`, `posix_spawn`, and `posix_spawn_file_actions_destroy` are the important APIs.

## Control Flow
The test creates file actions, adds a `dup2(3,4)` action for an invalid source fd, calls `posix_spawn` for `/bin/true`, expects an error path, destroys actions, and returns the accumulated result.

## Dependencies
Depends on `<spawn.h>`, `/bin/true`, and POSIX spawn support in libc and Valgrind syscall emulation.

## Integration Points
Targets Valgrind child-process setup and error reporting for spawn-time file actions.

## Risks
The variable `res` remains failure-valued when `posix_spawn` correctly fails, so harness expectations likely key on stderr rather than exit status. Misinterpreting the intended nonzero exit can produce false failures.

## Test/Build Signals
Primary signal is a `posix_spawn` perror showing the dup action failed. Build requires spawn APIs.
