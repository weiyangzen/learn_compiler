# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/_exit.c

## Purpose
terminates AMDGCN execution by writing the requested process status to the target-specific exit-value channel.

## Important APIs/Data Structures
Observed includes: `"exit-value.h"`, `<unistd.h>`. The central helper is `exit_with_status_and_signal` defined in `exit-value.h`.

## Control Flow
`_exit` is marked noreturn, forwards the status with signal value zero, and then relies on the target trap/termination path not to return.

## Dependencies
Depends on `<unistd.h>` for `_exit` declaration context and `exit-value.h` for the AMDGCN status publication mechanism.

## Integration Points
This is the low-level termination hook used by libc process-exit paths on AMDGCN.

## Risks
If the status channel or noreturn behavior is wrong, tests may hang or report incorrect exit statuses to the host runtime.

## Test/Build Signals
Signals are AMDGCN target builds plus runtime tests that exit with distinct statuses and confirm the host observes them.
