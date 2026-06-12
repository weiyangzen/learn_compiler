# Research: sources/newlib-cygwin/libgloss/epiphany/Makefile.inc

## Purpose
Defines the build/install/test recipe for the epiphany libgloss slice. It selects CRT objects, simulator or board libraries, linker scripts, and generated objects that make this architecture usable with newlib. The file is 56 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- The file exposes build metadata or assembly fragments rather than C data structures; its API surface is the object it contributes to the architecture BSP.

## Control flow
- Object lists and installation variables determine whether CRT files, simulator BSPs, board BSPs, linker scripts, and generated syscall stubs are built or copied.

## Dependencies
- No external source was inspected; dependencies are limited to the object/linker contract implied by this file and the architecture BSP build.

## Integration points
- Integrated by the libgloss build for `epiphany`; it controls which CRT, BSP library, and linker-script artifacts are installed for the target tuple.

## Risks
- Build variables are architecture ABI contracts; changing object order, installed CRT names, or linker-script names can silently break target links.

## Test/build signals
- Useful validation is configuring this target directory, running `make all`, and checking that the expected CRT objects, BSP archives, and linker scripts are produced.
