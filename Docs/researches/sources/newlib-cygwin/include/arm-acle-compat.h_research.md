# Research: sources/newlib-cygwin/include/arm-acle-compat.h

## Purpose
This header backfills ARM ACLE architecture feature macros for compilers that predate full ACLE predefined macro support. It derives standardized `__ARM_ARCH` and feature macros from older GCC ARM architecture defines.

## Important APIs/Data Structures
The exported surface is a set of preprocessor definitions such as `__ARM_ARCH`, `__ARM_ARCH_ISA_THUMB`, `__ARM_ARCH_ISA_ARM`, `__ARM_ARCH_PROFILE`, `__ARM_FEATURE_CLZ`, `__ARM_FEATURE_LDREX`, `__ARM_FEATURE_UNALIGNED`, `__ARM_FEATURE_SIMD32`, `__ARM_FEATURE_DSP`, `__ARM_FEATURE_QBIT`, `__ARM_FEATURE_SAT`, and `__ARM_BIG_ENDIAN`. It handles architecture families from ARMv2 through ARMv7 profiles.

## Control Flow
The header only acts when `__ARM_ARCH` is not already defined. It checks older architecture macros such as `__ARM_ARCH_7A__`, `__ARM_ARCH_7R__`, `__ARM_ARCH_7M__`, `__ARM_ARCH_6T2__`, `__ARM_ARCH_6M__`, `__ARM_ARCH_5TE__`, `__ARM_ARCH_4T__`, and earlier forms. Each branch defines the architecture level, available instruction sets, profile, and features. At the end, if no architecture was recognized, preprocessing fails with `#error Unable to determine architecture version.`

## Dependencies
The header depends on compiler predefined ARM macros and is only meaningful for ARM targets. It assumes GCC-style legacy macro names and explicitly does not handle ARMv8 because GCC gained ACLE support before that architecture generation.

## Integration Points
Code that uses ACLE feature tests can include this header to work with older GCC configurations. It is especially useful for runtime library routines that select implementations based on architecture features rather than compiler version.

## Risks
The compatibility mapping is incomplete by design. Some feature definitions, especially LDREX bitmasks and Thumb availability, are approximations based on architecture macros and may not represent all CPU tuning options. The ARMv5 branch checks `__ARM_ARCH_5TE__` inside a condition that also covers `__ARM_ARCH_5T__` and `__ARM_ARCH_5__`, so Thumb definition behavior should be reviewed carefully before changing.

## Test/Build Signals
Preprocessor tests should compile with representative legacy `__ARM_ARCH_*__` definitions and assert the derived ACLE macros. A negative test should confirm that an unrecognized ARM configuration triggers the final `#error`, while modern compilers that already define `__ARM_ARCH` leave this header mostly inert.
