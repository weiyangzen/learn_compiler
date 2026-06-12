# Research: sources/newlib-cygwin/libgloss/m68k/leds.c

## Purpose

Controls the seven-segment LED display on Motorola mc68ec0x0-style boards.

## Important APIs and Data Structures

Exports `led_putnum(char)` and `zylons()`. Uses `LED_ADDR`, bit-mask encodings for digits/hex letters, and external `delay(int)`.

## Control Flow

`led_putnum` maps ASCII digits, lowercase `a`-`f`, or space into a segment pattern and writes the LED memory address. `zylons` rotates a single active bit forever with delays.

## Dependencies

Depends on `leds.h`, memory-mapped LED hardware at `LED_ADDR`, and a delay function from board support.

## Integration Points

Included in IDP BSP object lists and available for diagnostics or board bring-up output.

## Risks

`led_putnum` does not range-check arbitrary characters after mapping; invalid input can index outside `num_bits`. `zylons` never returns.

## Test and Build Signals

Signals include expected LED patterns for hex characters and rotating display when `zylons` is invoked.
