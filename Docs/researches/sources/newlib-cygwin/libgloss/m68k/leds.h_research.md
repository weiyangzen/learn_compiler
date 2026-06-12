# Research: sources/newlib-cygwin/libgloss/m68k/leds.h

## Purpose

Declares LED address, bit masks, and helper prototypes for mc68ec0x0 board LEDs.

## Important APIs and Data Structures

Defines `LED_ADDR`, per-bit masks `LED_0` through `LED_7`, `LEDS_OFF`, `LEDS_ON`, `FUDGE(x)`, and prototypes for `led_putnum` and `zylons`.

## Control Flow

The header itself has no runtime flow; including code writes the LED address using the constants or calls helpers from `leds.c`.

## Dependencies

Depends on board hardware matching the hard-coded LED address and active-low bit convention.

## Integration Points

Used by `leds.c` and `mc68ec.c`, and indirectly by IDP board support builds.

## Risks

Hard-coded addresses are board-specific. `FUDGE` only maps 0-15 style values and is not a general formatter.

## Test and Build Signals

Signals include clean inclusion and correct LED active-low behavior on target hardware.
