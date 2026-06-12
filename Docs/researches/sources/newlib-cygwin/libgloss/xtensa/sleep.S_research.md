# Research: sources/newlib-cygwin/libgloss/xtensa/sleep.S

## Purpose

`sleep.S` implements Xtensa `sleep` and `usleep` using the processor cycle counter.

## Important APIs/Data Structures

- Exports `sleep` and `usleep`.
- `sleep` loops, calling `usleep(1000000)` once per second.
- `usleep` multiplies microseconds by `CPU_FREQUENCY_MHZ` and waits on `CCOUNT`, including overflow handling.

## Control Flow

`sleep` decrements a seconds counter and calls `usleep`. `usleep` computes target cycles from the CPU frequency, records start `CCOUNT`, handles target overflow if needed, and spins until the current counter reaches the target.

## Dependencies

It depends on `<soc/cpu.h>` for `CPU_FREQUENCY_MHZ` and the Xtensa `CCOUNT` register.

## Integration Points

`Makefile.inc` includes it in the board `libgloss.a` when ESP board support is enabled.

## Risks

The implementation is busy-waiting and assumes a fixed 40 MHz clock. Long delays and counter wrap are handled only for the computed target comparison pattern.

## Test/Build Signals

Runtime validation should measure approximate sleep/usleep duration against the board clock.
