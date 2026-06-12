# Research: sources/newlib-cygwin/libgloss/microblaze/crt3.S

## Purpose
Vector-less MicroBlaze ELF startup.

## Important APIs/Data Structures
Exports `_start` and `_exit`; does not define active vector branches.

## Control Flow
Initializes anchors and stack, calls `_crtinit`, passes return value to `exit`, and branches to zero in `_exit`.

## Dependencies
Depends on `_crtinit`, `exit`, and linker symbols for data anchors and stack.

## Integration Points
Used when vectors are supplied by another runtime, OS, or loader.

## Risks
Exceptions and interrupts are not handled by this CRT. It must not be used where standalone vector ownership is required.

## Test/Build Signals
Linked image should omit vector sections and still execute `main` when invoked by an external loader.
