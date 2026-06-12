# Research: sources/newlib-cygwin/libgloss/microblaze/crt2.S

## Purpose
MicroBlaze startup for bootstrapped standalone executables.

## Important APIs/Data Structures
Exports `_start`, `_exit`, and default vector branch labels for exceptions and interrupts.

## Control Flow
Starts directly at `_start`, sets anchors/stack, runs `_crtinit`, then `exit`; `_exit` branches to zero.

## Dependencies
Depends on `_crtinit`, `exit`, default handlers, and linker symbols.

## Integration Points
Used when another loader/boot stage transfers to the program rather than using reset vector code.

## Risks
Assumes the bootstrapping environment already handled reset placement. Exit-to-zero may not be meaningful under all loaders.

## Test/Build Signals
Bootstrapped image should enter `main` and vector labels should resolve.
