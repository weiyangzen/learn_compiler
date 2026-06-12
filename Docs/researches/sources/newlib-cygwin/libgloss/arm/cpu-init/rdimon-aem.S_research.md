# Research: sources/newlib-cygwin/libgloss/arm/cpu-init/rdimon-aem.S

## Purpose

`rdimon-aem.S` supplies ARM AEM validation-model CPU initialization code used with rdimon startup.

## Important APIs and Data Structures

Important elements include the CPU init hook symbol, exception/vector setup, memory or control-register initialization, semihosting diagnostics, and profile-specific assembly paths selected by ARM macros.

## Control Flow

Startup calls the CPU init hook before C runtime handoff. The assembly configures model-specific exception handling and execution environment, then returns so BSS clearing, constructors, and `main` can proceed. Exception paths are designed to terminate through semihosting diagnostics rather than continuing silently.

## Dependencies

It depends on ARM assembly syntax, `swi.h`/architecture headers through preprocessing, privileged CPU registers, and semihosting support compiled with `SEMIHOST_V2` and `ARM_RDI_MONITOR`.

## Integration Points

This file is built by `arm/cpu-init/Makefile.inc` and linked by specs targeting ARM AEM validation or foundation-style models.

## Risks

The code is hardware/profile-specific. Running it at the wrong privilege level or on an incompatible ARM profile can fault before useful diagnostics are available.

## Test and Build Signals

Build signals are successful preprocessing and assembly for intended ARM profiles. Runtime signals include installed exception handling and stable transition from startup to application code.
