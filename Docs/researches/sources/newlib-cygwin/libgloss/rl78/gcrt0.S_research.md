# Research: sources/newlib-cygwin/libgloss/rl78/gcrt0.S

## Purpose
Profiling-enabled RL78 startup variant that enables `_mcount` instrumentation support.

## Important APIs/Data Structures
Defines `PROFILE_SUPPORT`, exports `__mcount`, and otherwise layers on the normal RL78 startup structure.

## Control Flow
Startup follows the normal reset-to-main path while adding profiling hooks expected by instrumented code.

## Dependencies
Depends on `mcount.c`, RL78 startup/linker layout, and compiler-emitted profiling calls.

## Integration Points
Built as `gcrt0.o` by the RL78 make fragment for profiled builds.

## Risks
Profiling startup must preserve the same ABI state as normal `crt0.o`; otherwise instrumentation changes program behavior.

## Test/Build Signals
Profiled RL78 test links without unresolved `__mcount` and emits usable `gmon` data at cleanup.
