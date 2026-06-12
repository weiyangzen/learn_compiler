# Research: sources/newlib-cygwin/libgloss/m68k/cf-isv.S

## Purpose

Defines the ColdFire interrupt vector table in `.interrupt_vector`.

## Important APIs and Data Structures

Exports `__interrupt_vector`. Macros `SLOT`, `ISR`, `TRAP`, `FP`, `UNIMP_OPCODE`, and `BREAKPOINT_DEBUG` emit longword handler addresses for vectors 0-255.

## Control Flow

The table starts with `__stack` and `__reset`, lists core exception handlers, emits trap and FP entries, then fills peripheral interrupt ranges with generic interrupt symbols.

## Dependencies

Depends on all referenced `__...` handler symbols from `cf-isrs.c`, linker placement of `.interrupt_vector`, and startup code setting VBR to this table.

## Integration Points

`cf-crt1.c` installs this vector table through the hardware init hook. Linker scripts place it where the CPU or VBR can use it.

## Risks

The vector order is architectural and must not drift. Missing handlers or wrong section placement causes early exceptions to jump to invalid addresses.

## Test and Build Signals

Signals include `__interrupt_vector` appearing in the image, VBR initialized to it, and all 256 vector entries linking successfully.
