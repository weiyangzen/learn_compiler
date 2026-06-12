# Research: sources/newlib-cygwin/libgloss/aarch64/Makefile.inc

## Purpose

`Makefile.inc` wires the AArch64 libgloss semihosting runtime into the multilib build. It selects librdimon contents, startup objects, copied specs files, and the CPU initialization include for AArch64 bare-metal targets.

## Important APIs and Data Structures

Key build variables are `multilibtool_LIBRARIES`, `multilibtool_DATA`, `%C%_librdimon_a_SOURCES`, `%C%_librdimon_a_CPPFLAGS`, `%C%_SPECS`, and `CLEANFILES`. The file also defines explicit rules for `crt0.o`, `rdimon-crt0.o`, and copied `%.specs` outputs based on `$(AARCH64_OBJTYPE)`.

## Control Flow

The build first adds `librdimon.a` from the semihosting syscall sources, compiles the library with `-DSEMIHOST_V2 -DARM_RDI_MONITOR`, installs both plain and RDI-enabled startup objects, copies object-format-specific specs into generic names, and finally includes `aarch64/cpu-init/Makefile.inc`.

## Dependencies

It depends on Automake fragment substitution tokens `%C%` and `%D%`, `AM_CPPFLAGS`, `CPPASCOMPILE`, `AARCH64_OBJTYPE`, and the listed AArch64 C/assembly sources. The included CPU-init fragment supplies validation-model setup objects.

## Integration Points

This fragment is consumed by the top-level libgloss Automake machinery. Specs files selected here control linker defaults, while `librdimon.a` integrates `_exit`, `_kill`, syscalls, and libc helper wrappers with `crt0.S`.

## Risks

The main risk is stale source or data lists: missing a syscall source breaks libc symbols, while wrong preprocessor flags change semihosting ABI behavior. The specs copy rule also assumes matching object-format-prefixed specs exist.

## Test and Build Signals

Build signals are successful multilib creation of `librdimon.a`, `crt0.o`, `rdimon-crt0.o`, copied AArch64 specs, and CPU-init objects. Link tests should confirm rdimon specs pull the semihosting startup and library together.
