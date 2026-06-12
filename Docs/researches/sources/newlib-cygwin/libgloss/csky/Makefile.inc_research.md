# Research: sources/newlib-cygwin/libgloss/csky/Makefile.inc

## Purpose
Defines the build/install/test recipe for the csky libgloss slice. It selects CRT objects, simulator or board libraries, linker scripts, and generated objects that make this architecture usable with newlib. The file is 36 lines and belongs to the `csky` libgloss area.

## Important APIs/data structures
- The file exposes build metadata or assembly fragments rather than C data structures; its API surface is the object it contributes to the architecture BSP.

## Control flow
- Object lists and installation variables determine whether CRT files, simulator BSPs, board BSPs, linker scripts, and generated syscall stubs are built or copied.

## Dependencies
- No external source was inspected; dependencies are limited to the object/linker contract implied by this file and the architecture BSP build.

## Integration points
- Integrated by the libgloss build for `csky`; it controls which CRT, BSP library, and linker-script artifacts are installed for the target tuple.
- The hosted path is compile-time gated by `HOSTED`, so the same source can either talk to GDB remote file I/O or return unsupported-operation errors.

## Risks
- Build variables are architecture ABI contracts; changing object order, installed CRT names, or linker-script names can silently break target links.
- Hosted and unhosted builds diverge at preprocessor time; missing `HOSTED` coverage can leave libc calls returning `ENOSYS`.

## Test/build signals
- Useful validation is configuring this target directory, running `make all`, and checking that the expected CRT objects, BSP archives, and linker scripts are produced.
