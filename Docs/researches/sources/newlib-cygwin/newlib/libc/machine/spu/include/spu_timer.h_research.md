# Research: sources/newlib-cygwin/newlib/libc/machine/spu/include/spu_timer.h

## Purpose
Declares the public SPU timer API, constants, and callback-oriented entry points used by programs to create, start, stop, and free decrementer-backed timers.

## Important APIs/Data Structures
Public macros/constants include `_SPU_TIMER_H_`, `SPU_TIMER_NTIMERS`, `SPU_TIMER_MIN_INTERVAL`, `SPU_CLOCK_ERR_NOT_RUNNING`, `SPU_CLOCK_ERR_STILL_RUNNING`, `SPU_CLOCK_ERR_TIMERS_ACTIVE`, `SPU_TIMER_ERR_INVALID_PARM`, `SPU_TIMER_ERR_NONE_FREE`, `SPU_TIMER_ERR_INVALID_ID`, `SPU_TIMER_ERR_ACTIVE`, `SPU_TIMER_ERR_NOT_ACTIVE`, `SPU_TIMER_ERR_NOCLOCK`, `SPU_TIMER_ERR_FREE`, `SPU_TIMER_ERR_NOT_STOPPED`. Types include none visible. API names include `spu_clock_start`, `spu_clock_stop`, `spu_clock_read`, `spu_timer_alloc`, `spu_timer_free`, `spu_timer_start`, `spu_timer_stop`, `spu_timebase`, `spu_slih_register`, `spu_clock_slih`.

## Control Flow
The header itself only declares the API. Runtime flow is implemented by the timer service files that allocate timer slots, program the decrementer, dispatch callbacks, and update the software timebase.

## Dependencies
Depends on SPU integer types, callback function conventions, and the private timer implementation.

## Integration Points
Applications include this header, while `spu_timer_svcs.c`, stop/free modules, and interrupt handlers implement the declared behavior.

## Risks
Risks include public/private API mismatch, callback ABI errors, and timer IDs becoming invalid after free/stop transitions.

## Test/Build Signals
Build signals are clean inclusion by user code and timer modules. Runtime signals are timer lifecycle tests and callback delivery with correct IDs.
