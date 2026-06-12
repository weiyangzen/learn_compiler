# Research: sources/newlib-cygwin/libgloss/pa/op50nled.c

## Purpose
Provides OP50N LED display routines used by PA diagnostics and board support tests.

## Important APIs/Data Structures
Important functions include `delay`, `led_putnum`, `strobe`, `zylons`. State is held in memory-mapped `leds`, `curled`, `dir`, and small delay counters; `LED_ADDR` and LED bit masks come from `op50n.h`.

## Control Flow
`led_putnum` translates a nibble into LED state, while animation helpers such as `zylons` and `strobe` update `curled`/`dir`, write the LED register, and call `delay` between visible states.

## Dependencies
Depends on the OP50N header, memory-mapped LED hardware, and generic PA test code that calls `led_putnum`.

## Integration Points
Built into `libop50n.a` with OP50N monitor I/O, giving PA test programs a board-visible numeric/debug output path.

## Risks
Busy-wait delay timing depends on compiler optimization and CPU speed. Direct volatile-like hardware access is represented through a raw pointer, so portability and optimization behavior are fragile.

## Test/Build Signals
Successful compilation plus visible LED strobe/number output during `op50n-test` execution are the strongest signals.
