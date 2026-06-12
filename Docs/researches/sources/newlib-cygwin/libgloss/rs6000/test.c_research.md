# Research: sources/newlib-cygwin/libgloss/rs6000/test.c

## Purpose
RS/6000 board-support smoke test for low-level output, numeric formatting, input, and completion signaling.

## Important APIs/Data Structures
Uses `led_putnum`, `putDebugChar`, `print`, `putnum`, `outbyte`, and `inbyte`, with a small stack buffer for input.

## Control Flow
`main` emits marker characters, prints strings and numbers, reads input into a buffer, echoes it, and prints a completion message.

## Dependencies
Depends on whichever RS/6000 BSP supplies console and numeric helpers.

## Integration Points
The makefile links this source into simulator, MVME, Yellowknife, ADS, MBX, and Xilinx test variants.

## Risks
The old-style C and undeclared helper assumptions are sensitive to strict compiler modes; behavior varies by board console implementation.

## Test/Build Signals
Successful `*-test.x`, `*.dis`, and `*.srec` generation plus visible console output validate the BSP.
