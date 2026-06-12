# Research: sources/newlib-cygwin/libgloss/pa/op50n.h

## Purpose
Defines OP50N board LED constants and a nibble-to-display helper used by PA board diagnostics.

## Important APIs/Data Structures
Macros include `FUDGE`, `LED_0`, `LED_1`, `LED_2`, `LED_3`, `LED_4`, `LED_ADDR`, `__OP50N_H__`. `LED_ADDR` identifies the memory-mapped LED byte, `LED_0` through `LED_4` encode LED bits, and `FUDGE(x)` maps hex nibbles to displayable ASCII-ish values; `led_putnum(char)` is declared for LED output.

## Control Flow
The header has no runtime flow; including C files use the macros to write LED patterns or display numeric nibbles.

## Dependencies
Depends on the OP50N LED register being mapped at `0xfc000059` and on `op50nled.c` providing `led_putnum`.

## Integration Points
Included by OP50N board support code and linked into `libop50n.a`.

## Risks
Hard-coded addresses are unsafe outside the OP50N memory map. The `FUDGE` macro evaluates its argument multiple times, so callers should avoid side effects.

## Test/Build Signals
Compilation of `op50nled.o` and visible LED patterns on an OP50N board are the main signals.
