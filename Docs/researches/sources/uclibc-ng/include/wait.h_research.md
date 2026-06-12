# Research: sources/uclibc-ng/include/wait.h

## Purpose
Provides compatibility for including `<wait.h>` by forwarding to `<sys/wait.h>`.

## Important APIs/Data Structures
No direct declarations are present. Wait status macros, `pid_t` interactions, and wait functions are inherited from `sys/wait.h`.

## Control Flow
The file contains a single include directive and no independent conditional logic.

## Dependencies
Depends entirely on `sys/wait.h` for include guards, types, and feature-test behavior.

## Integration Points
Maintains compatibility with legacy code using `<wait.h>` instead of the POSIX `<sys/wait.h>` path.

## Risks
Any breakage in `sys/wait.h` propagates here. The absence of a local guard is safe only if the delegated header remains robust.

## Test/Build Signals
Compile a small translation unit including `<wait.h>` and using `waitpid`/status macros. Runtime behavior is covered by `sys/wait.h` tests.
