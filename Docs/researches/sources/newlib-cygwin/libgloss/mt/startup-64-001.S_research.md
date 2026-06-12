# Research: sources/newlib-cygwin/libgloss/mt/startup-64-001.S

## Purpose
This mt startup fragment initializes target runtime state before C code runs.

## Important APIs/Data Structures
Important symbols: `__boot_start`, `_DEV0_INTERRUPT_REG`, `_DEV1_INTERRUPT_REG`, `_DEV2_INTERRUPT_REG`, `_DEV3_INTERRUPT_REG`, `_DEV4_INTERRUPT_REG`, `_DEV5_INTERRUPT_REG`, `_DEV6_INTERRUPT_REG`, `_DEV7_INTERRUPT_REG`, `_INTERRUPT_MASK_REG`, `_MS_DEC_AUTO_INCREMENT_REG`, `_MS_DEC_SKIP_FACTOR_REG`, plus 36 more. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
The startup code defines boot or reset vectors, initializes board-specific registers/memory regions, and bridges into the common C runtime entry path for its MT board variant.

## Dependencies
It depends on MT linker scripts and memory-mapped control/debug register names defined in the same assembly source.

## Integration Points
It is assembled into the mt libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MT `Makefile.in` builds this into `libsim.a` or installs it as a CRT/startup object, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
