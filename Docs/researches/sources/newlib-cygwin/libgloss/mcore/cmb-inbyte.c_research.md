# Research: sources/newlib-cygwin/libgloss/mcore/cmb-inbyte.c

## Purpose
Placeholder CMB input hook.

## Important APIs/Data Structures
`inbyte(void)`.

## Control Flow
Returns `-1` immediately.

## Dependencies
`<_ansi.h>`.

## Integration Points
Satisfies low-level input references when no UART receive implementation is provided.

## Risks
All input appears as EOF/error.

## Test/Build Signals
Runtime signal is deterministic `-1` input.
