# Research: sources/valgrind/coregrind/pub_core_stacks.h

## Purpose
Declares stack registration and stack-switch detection helpers.

## Important APIs/Data Structures
Exports `VG_(register_stack)`, `VG_(deregister_stack)`, `VG_(change_stack)`, `VG_(stack_limits)`, `VG_(unknown_SP_update_w_ECU)`, and `VG_(unknown_SP_update)`.

## Control Flow
Stacks are registered with inclusive low/high address bounds. Runtime stack pointer updates detect unknown stack changes and associate them with optional execution context IDs.

## Dependencies
Includes `pub_core_basics.h`; update helpers use `VG_REGPARM` calling conventions.

## Integration Points
Used by client stack tracking, tools detecting stack switches, pthread/alternate stacks, and stacktrace/context attribution.

## Risks
Bounds are inclusive and `register_stack` accepts reversed start/end for compatibility. Calling convention changes can break generated instrumentation calling update helpers.

## Test/Build Signals
Tests should cover registration/deregistration, bound swapping, limit lookup by SP, stack changes, and unknown SP update callbacks from generated code.
