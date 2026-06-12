# Research: sources/newlib-cygwin/libgloss/visium/sim-syscalls.c

## Purpose

`sim-syscalls.c` builds the Visium hosted syscall implementation in simulator mode.

## Important APIs/Data Structures

- Defines `TARGET_SIM`.
- Includes `syscalls.c` directly.
- Selects the `_sim_fileio_register` backend inside `syscalls.c`.

## Control Flow

The preprocessor defines `TARGET_SIM` before compiling the shared implementation, so `do_syscall` writes action/parameter fields to the simulator file-I/O register instead of issuing the software interrupt sequence.

## Dependencies

It depends entirely on `syscalls.c` and simulator-provided symbols such as `_sim_fileio_register`, `_sim_cmdline_header`, and `_sim_clock`.

## Integration Points

`Makefile.inc` includes this file in `libsim.a` to separate simulator-hosted behavior from debug-hosted behavior.

## Risks

Including a C implementation file creates a second object variant; duplicate inclusion in one archive would create duplicate symbols. Simulator symbols must exist at link/runtime.

## Test/Build Signals

Build signal is `libsim.a` containing the TARGET_SIM variant. Runtime signal is successful file I/O through `_sim_fileio_register`.
