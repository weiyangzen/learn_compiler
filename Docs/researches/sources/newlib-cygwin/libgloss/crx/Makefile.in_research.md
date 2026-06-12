# Research: sources/newlib-cygwin/libgloss/crx/Makefile.in

## Purpose
Defines the build/install/test recipe for the crx libgloss slice. It selects CRT objects, simulator or board libraries, linker scripts, and generated objects that make this architecture usable with newlib. The file is 158 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- The file exposes build metadata or assembly fragments rather than C data structures; its API surface is the object it contributes to the architecture BSP.

## Control flow
- Primary make targets route through `all`, `test`, `install`, `install-crt`, `install-sim`, `install-hndl`, `install-info`.
- Object lists and installation variables determine whether CRT files, simulator BSPs, board BSPs, linker scripts, and generated syscall stubs are built or copied.

## Dependencies
- Runtime/link dependencies: user program `main`.

## Integration points
- Integrated by the libgloss build for `crx`; it controls which CRT, BSP library, and linker-script artifacts are installed for the target tuple.

## Risks
- Build variables are architecture ABI contracts; changing object order, installed CRT names, or linker-script names can silently break target links.

## Test/build signals
- A `test` target is present and delegates to simulator/board-specific test variables when configured.
- The `install` target is a build signal because it copies CRT/BSP artifacts to the target libgloss install directory.
- Useful validation is configuring this target directory, running `make all`, and checking that the expected CRT objects, BSP archives, and linker scripts are produced.

## File-Specific Notes
- Key variables observed: `DESTDIR`, `srcdir`, `objdir`, `srcroot`, `objroot`, `prefix`, `exec_prefix`, `host_alias`, `target_alias`, `bindir`, `libdir`, `tooldir`, ... .
- Key targets observed: `all`, `${H_BSP}`, `${SIM_BSP}`, `.PHONY`, `test`, `hndl-test`, `hndl-test.x`, `hndl-test.dis`, `sim-test`, `sim-test.x`, `sim-test.dis`, `.c.S`, ... .
