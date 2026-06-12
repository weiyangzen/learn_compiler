# Research: sources/newlib-cygwin/libgloss/Makefile.am

## Purpose
Defines the Automake build entry point for `libgloss`, selecting target subdirectories and forwarding toolchain/build variables into recursive builds.

## Important APIs/Data Structures
`SUBDIRS = @subdirs@ .` drives configured recursion. `ACLOCAL_AMFLAGS` points to `../config`. `FLAGS_TO_PASS` forwards compiler, assembler, linker, flags, prefix, exec prefix, target alias, and multilib values. Conditional blocks append `doc` and many architecture-specific directories to `toollib_LIBRARIES`.

## Control Flow
Automake processes conditionals such as `HAVE_DOC`, `CONFIG_AARCH64`, `CONFIG_ARM`, `CONFIG_RISCV`, and `CONFIG_XTENSA` to include the libraries relevant to the configured target. Recursive make receives the forwarded variables.

## Dependencies
Depends on configure-generated substitutions and Automake conditionals. Architecture subdirectories must provide corresponding library build rules.

## Integration Points
Integrates newlib/libgloss board support libraries into the top-level build and install flow for embedded targets.

## Risks
Missing or incorrect configure conditionals can omit a target library or include a nonexistent directory. Recursive variable forwarding is fragile if new build variables are not added consistently.

## Test/Build Signals
Build validation comes from running `autoreconf`/Automake generation and configuring representative targets. Matrix builds should verify each `CONFIG_*` conditional, docs inclusion, multilib propagation, and install library outputs.
