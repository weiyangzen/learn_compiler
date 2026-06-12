# Research: sources/newlib-cygwin/libgloss/crx/intable.c

## Purpose
Defines default interrupt, trap, or exception vector wiring for crx startup code, giving unhandled events a predictable dispatch path. The file is 37 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- Included interfaces: `<stdio.h>`, `<sys/libh.h>`.
- Defines `_dispatch_table`, a fixed dispatch-vector array populated with CRX exception handlers.

## Control flow
- Exception dispatch tables and handlers provide default routing for architecture traps, generally delegating back to a host-service trap or looping in a default handler.

## Dependencies
- Direct includes are `<stdio.h>`, `<sys/libh.h>`.

## Integration points
- Integrated as a crx support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Source comments identify the component as: intable.c -- CompactRISC default dispatch table definition #include <stdio.h>
