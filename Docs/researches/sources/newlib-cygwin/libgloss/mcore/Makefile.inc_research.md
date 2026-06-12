# Research: sources/newlib-cygwin/libgloss/mcore/Makefile.inc

## Purpose
Automake fragment defining MCore libgloss install data, startup object, simulator library, and CMB board library composition.

## Important APIs/Data Structures
`MCORE_BUILD_ELF`, `MCORE_BUILD_PE`, `multilibtool_DATA`, `libsim.a`, `libcmb.a`, `crt0.o`, and source lists for common syscalls.

## Control Flow
Conditional blocks copy the correct linker script/specs, then list startup and library sources for simulator and CMB builds.

## Dependencies
Depends on Automake variables, target conditionals emitted by `acinclude.m4`, and files in the MCore libgloss directory.

## Integration Points
Controls which objects are included in the multilib install and which syscall backend each board library exposes.

## Risks
Wrong conditionals can install PE artifacts for ELF or vice versa; duplicate `cmb.ld`/`cmb.specs` targets rely on mutually exclusive conditions.

## Test/Build Signals
Build signal is generation of `crt0.o`, `libsim.a`, `libcmb.a`, and copied `cmb.ld`/`cmb.specs` for the configured target.
