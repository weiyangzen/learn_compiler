# Research: sources/newlib-cygwin/newlib/libc/machine/spu/spu_timer_internal.h

## Purpose
Defines the private SPU timer implementation state, timer lists, decrementer helpers, and shared globals used by the timer service modules.

## Important APIs/Data Structures
Important types include `spu_timer_state`, `spu_timer`. Helper APIs/globals include `__enable_spu_decr`, `__disable_spu_decr`, `__spu_timer_start`, `__reset_spu_decr` plus global timer-list declarations. Constants/macros include `_SPU_TIMER_INTERNAL_H_`, `DECR_MAX`, `CLOCK_START_VALUE`, `MIN_INTVL`, `MAX_INTVL`, `TIMER_INTERVAL_WINDOW`, `__likely`, `__unlikely`, `ABORT`.

## Control Flow
Inline helpers disable or enable the decrementer by manipulating SPU event masks and acknowledgements. The C modules move `spu_timer_t` records among free, active, handled, and stopped lists and reset the decrementer according to the next timeout.

## Dependencies
Depends on `<spu_intrinsics.h>`, `<spu_mfcio.h>`, interrupt/decrementer channel semantics, and the public timer API.

## Integration Points
Included by clock, timer start/stop/free, SLIH, and FLIH modules so they share one private state layout and helper vocabulary.

## Risks
Risks include interrupt-mask races, list-state corruption, timer interval underflow/overflow, and assumptions about 16-byte alignment of timer fields.

## Test/Build Signals
Build signals are consistent declarations across timer modules. Runtime signals are timer allocation, stop, restart, interrupt delivery, and timebase accounting tests under nested interrupt conditions.
