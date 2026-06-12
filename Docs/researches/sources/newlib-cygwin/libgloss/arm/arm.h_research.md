# Research: sources/newlib-cygwin/libgloss/arm/arm.h

## Purpose

`arm.h` centralizes ARM architecture feature predicates and CPSR constants for libgloss ARM code.

## Important APIs and Data Structures

Important macros are `PREFER_THUMB`, `THUMB1_ONLY`, `THUMB_VXM`, `HAVE_CALL_INDIRECT`, CPSR mode constants, `CPSR_T_BIT`, interrupt masks, and `CPSR_M_MASK`. It includes `arm-acle-compat.h`.

## Control Flow

The header derives feature macros from compiler architecture predefined values. Other ARM assembly/C files use these normalized predicates to choose semihosting instructions, call sequences, and mode handling.

## Dependencies

It depends on ACLE compatibility definitions and compiler-provided ARM ISA/profile macros.

## Integration Points

This file is a shared decision point for ARM startup, SWI headers, monitor code, and other architecture-specific support.

## Risks

Incorrect predicate logic can select `bkpt` versus `svc` paths or invalid ARM/Thumb instruction sequences for a core.

## Test and Build Signals

Build signals are warning-free preprocessing across ARM, Thumb-1, Thumb-2, A/R/M profile targets. Runtime signals include valid semihosting traps and mode manipulation on selected cores.
