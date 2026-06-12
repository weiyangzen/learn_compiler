# Research: sources/newlib-cygwin/libgloss/arm/Makefile.inc

## Purpose

`arm/Makefile.inc` defines ARM libgloss build products for multiple semihosting and monitor configurations.

## Important APIs and Data Structures

Key build data includes conditional `crt0.o`, Linux `libgloss-linux.a`, RedBoot startup/syscalls, `librdpmon.a`, `librdimon.a`, `librdimon-v2m.a`, specs and linker-script copy rules, and CPU-init inclusion.

## Control Flow

The fragment accumulates specs, archives, startup objects, and special compile rules. It builds RedBoot syscalls with semihosting v2 flags, compiles rdimon variants with `ARM_RDI_MONITOR`, and copies object-format-prefixed specs/ld files into generic install names.

## Dependencies

It depends on Automake tokens, `MAY_SUPPLY_SYSCALLS`, `ARM_OBJTYPE`, ARM source files outside and inside this work item, and `cpu-init/Makefile.inc`.

## Integration Points

This is the central build selection layer for ARM libgloss startup and syscall backends.

## Risks

The fragment has many runtime variants, so source-list or flag drift can affect only one specs path. Copy rules assume matching object-format files exist.

## Test and Build Signals

Build signals include all requested ARM archives, startup objects, specs, linker scripts, and CPU-init objects building under the selected target.
