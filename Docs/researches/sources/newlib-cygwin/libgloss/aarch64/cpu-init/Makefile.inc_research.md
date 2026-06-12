# Research: sources/newlib-cygwin/libgloss/aarch64/cpu-init/Makefile.inc

## Purpose

`cpu-init/Makefile.inc` adds the AArch64 validation-model CPU initialization object to libgloss install data.

## Important APIs and Data Structures

The fragment appends `aem-el3-init.o` to `multilibtool_DATA` and adds an explicit assembly rule that compiles `rdimon-aem-el3.S` with `-DSEMIHOST_V2 -DARM_RDI_MONITOR`.

## Control Flow

When the architecture fragment includes this file, Automake gains a target for the EL3 initialization object. The assembler preprocessing step injects the same semihosting feature flags used by rdimon startup and syscall code.

## Dependencies

It depends on the parent AArch64 Automake context, `CPPASCOMPILE`, and the assembly source `rdimon-aem-el3.S`.

## Integration Points

The object produced here is referenced by AArch64 specs for Arm AEM validation environments, where startup needs vector setup and memory mapping before C code runs.

## Risks

The object is tightly tied to EL3 and semihosting assumptions. Building it with mismatched flags or using it on an incompatible profile can produce privileged-register faults.

## Test and Build Signals

Build signals are successful assembly of `aem-el3-init.o`. Runtime signals include `_cpu_init_hook` installing vectors and enabling the intended memory setup before `main()`.
