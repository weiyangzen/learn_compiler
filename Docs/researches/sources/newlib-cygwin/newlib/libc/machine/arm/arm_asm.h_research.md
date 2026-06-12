# Research: sources/newlib-cygwin/newlib/libc/machine/arm/arm_asm.h

Purpose: Provides ARM assembly compatibility macros for ISA levels, attributes, protection features, and function entry/exit conventions.

Important APIs/data structures: Defines ISA feature macros such as `_ISA_ARM_7`, protection flags such as `HAVE_PAC_LEAF`, stack alignment controls, and assembler macros used by ARM machine assembly.

Control flow: No runtime control flow; compile-time feature detection from `arm-acle-compat.h` and compiler macros selects macro definitions.

Dependencies: Includes `arm-acle-compat.h` and depends on ARM architecture, Thumb, PAC, BTI, and assembler mode macros.

Integration points: Included by Thumb-2 AEABI helpers, `memchr.S`, `memcpy-armv7m.S`, and other ARM assembly to normalize syntax and metadata.

Risks: Central macro mistakes affect many assembly sources; PAC/BTI handling must match toolchain and architecture support.

Test/build signals: Assemble ARM, Thumb, Thumb-2, PAC, and BTI configurations; inspect generated symbols and landing-pad directives when relevant.
