# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/exit-value.h

## Purpose
defines the AMDGCN helper used to publish exit status and signal information to the runtime and stop execution.

## Important APIs/Data Structures
Macros observed: `_AMDGCN_EXIT_VALUE_H_`. The key internal API is the noreturn `exit_with_status_and_signal` helper.

## Control Flow
The helper writes status/signal values through target-specific state and executes the termination path; callers such as `_exit` and `abort` pass different signal values.

## Dependencies
The file is self-contained apart from compiler/target support for AMDGCN builtins or inline assembly used by the helper body.

## Integration Points
Included by AMDGCN `_exit.c` and `abort.c` to keep status encoding consistent.

## Risks
This is the common termination primitive, so any encoding or memory-ordering bug affects all program exits on AMDGCN.

## Test/Build Signals
Runtime tests should distinguish clean exit statuses from abort/signal exits under the AMDGCN host runner.
