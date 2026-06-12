# Research: sources/newlib-cygwin/libgloss/m68k/fido-handler.c

## Purpose

Provides a template default interrupt handler for many Fido vector symbols.

## Important APIs and Data Structures

Defines `HANDLER()` as an `interrupt_handler`; the actual symbol name is supplied by the Makefile through `-DHANDLER=_NameHandler`.

## Control Flow

On entry it moves saved status and program-counter words from the exception stack into `d0` and `d1` for debugger inspection, then executes `sleep`.

## Dependencies

Depends on GCC interrupt-handler support, Fido/m68k exception frame layout, and the Makefile compiling this source once per handler name.

## Integration Points

The generated objects satisfy the vector-table references in `fido-crt0.S` and form part of `libfido.a`.

## Risks

Default handlers sleep rather than recover. The stack offsets used for saved SR/PC are architecture-specific.

## Test and Build Signals

Signals include one object per `FIDO_HANDLERS` entry and debuggable `d0`/`d1` values when an unhandled interrupt fires.
