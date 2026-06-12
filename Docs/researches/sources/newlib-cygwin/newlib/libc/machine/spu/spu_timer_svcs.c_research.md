# Research: sources/newlib-cygwin/newlib/libc/machine/spu/spu_timer_svcs.c

## Purpose
Implements SPU timer service component `spu_timer_svcs`, managing timer allocation, callback dispatch, stop/free operations, or interrupt registration.

## Important APIs/Data Structures
Defines function(s) `spu_timer_alloc`, `spu_timer_start`. Includes `spu_timer.h`, `spu_timer_internal.h`. Notable helper calls/macros include `__attribute__`, `aligned`, `spu_timer_alloc`, `void`, `spu_readch`, `spu_extract`, `spu_sub`, `spu_cntlz`, `spu_promote`, `spu_idisable`, `__likely`, `spu_ienable`, `spu_timer_start`, `__spu_timer_start`.

## Control Flow
The code manipulates timer records in the free, active, handled, or stopped lists, disables the decrementer around critical sections, updates timeout deltas, and schedules the next decrementer interval or invokes registered handlers as appropriate.

## Dependencies
Depends on `spu_timer_internal.h`, the public timer header, SPU event/decrementer channels, and shared timer-list globals.

## Integration Points
Cooperates with the FLIH assembly handler and other timer service modules to provide the public SPU timer API and profiling timer callbacks.

## Risks
Risks include list corruption, timer ID reuse mistakes, interrupt races, callback reentrancy, and interval arithmetic overflow.

## Test/Build Signals
Runtime signals are create/start/stop/free tests, repeated interval timers, callback ordering, and interrupt delivery under concurrent timer changes.
