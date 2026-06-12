# Research: sources/newlib-cygwin/libgloss/or1k/timer.c

## Purpose
Implements OR1K tick timer setup, control, and tick accounting.

## Important APIs/Data Structures
Exports `_or1k_timer_interrupt_handler`, `or1k_timer_init`, `or1k_timer_set_period`, `or1k_timer_set_handler`, `or1k_timer_set_mode`, `or1k_timer_enable`, `or1k_timer_disable`, `or1k_timer_restore`, `or1k_timer_pause`, `or1k_timer_reset`, `or1k_timer_get_ticks`, and `or1k_timer_reset_ticks`.

## Control Flow
Initialization checks tick timer presence in UPR, computes period from board clock and requested Hz, writes TTMR/TTCR, resets tick state, and registers the default handler on exception 0x5. The default handler increments ticks, restores restart mode and interrupt enable, clears pending, and writes TTMR. Control helpers modify TTMR mode/IE and SR TEE bits.

## Dependencies
Depends on `or1k-support.h`, `or1k-sprs.h`, `or1k-internals.h`, and board clock frequency.

## Integration Points
Used by applications through public timer APIs and by `_sbrk_r`/critical sections to suppress timer interrupts.

## Risks
No guard against `hz == 0`, so division by zero is possible. Period is masked to 28 bits, which can silently truncate low frequencies or high clocks.

## Test/Build Signals
Tests should cover timer absent/present cases, tick increments, custom handler replacement, enable/disable/restore preservation, and zero/large Hz caller validation.
