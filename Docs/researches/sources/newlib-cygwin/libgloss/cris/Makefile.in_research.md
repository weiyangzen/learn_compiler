# Research: sources/newlib-cygwin/libgloss/cris/Makefile.in

## Purpose
Defines the build/install/test recipe for the cris libgloss slice. It selects CRT objects, simulator or board libraries, linker scripts, and generated objects that make this architecture usable with newlib. The file is 280 lines and belongs to the `cris` libgloss area.

## Important APIs/data structures
- The file exposes build metadata or assembly fragments rather than C data structures; its API surface is the object it contributes to the architecture BSP.

## Control flow
- Primary make targets route through `all`, `libnosys.a`, `test`, `crt0.o`, `crt1.o`, `install`, `install-bsp`, `install-sim`.
- Object lists and installation variables determine whether CRT files, simulator BSPs, board BSPs, linker scripts, and generated syscall stubs are built or copied.

## Dependencies
- Runtime/link dependencies: user program `main`.

## Integration points
- Integrated by the libgloss build for `cris`; it controls which CRT, BSP library, and linker-script artifacts are installed for the target tuple.

## Risks
- Build variables are architecture ABI contracts; changing object order, installed CRT names, or linker-script names can silently break target links.

## Test/build signals
- A `test` target is present and delegates to simulator/board-specific test variables when configured.
- The `install` target is a build signal because it copies CRT/BSP artifacts to the target libgloss install directory.
- Useful validation is configuring this target directory, running `make all`, and checking that the expected CRT objects, BSP archives, and linker scripts are produced.

## File-Specific Notes
- Key variables observed: `DESTDIR`, `srcdir`, `objdir`, `srcroot`, `objroot`, `prefix`, `exec_prefix`, `host_alias`, `target_alias`, `bindir`, `libdir`, `tooldir`, ... .
- Key targets observed: `SYSCALL_CFILES`, `$(sort ${ALL_INSTALL_FILES`, `all`, `${SIM_BSP}`, `${BSP_BSP}`, `${LIN_BSP}`, `libnosys.a`, `$(objroot)/newlib/libnosys.a`, `.PHONY`, `test`, `sim-test`, `sim-test.x`, ... .
