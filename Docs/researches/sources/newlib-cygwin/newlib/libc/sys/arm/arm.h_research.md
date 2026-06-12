# Research: sources/newlib-cygwin/newlib/libc/sys/arm/arm.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 91 lines / 3661 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_LIBGLOSS_ARM_H`
- `PREFER_THUMB`
- `THUMB1_ONLY`
- `THUMB_VXM`
- `HAVE_CALL_INDIRECT`
- `CPSR_M_USR` = `0x00	/* User mode.  */`
- `CPSR_M_FIQ` = `0x01	/* Fast Interrupt mode.  */`
- `CPSR_M_IRQ` = `0x02	/* Interrupt mode.  */`
- `CPSR_M_SVR` = `0x03	/* Supervisor mode.  */`
- `CPSR_M_MON` = `0x06	/* Monitor mode.  */`
- `CPSR_M_ABT` = `0x07	/* Abort mode.  */`
- `CPSR_M_HYP` = `0x0A	/* Hypervisor mode.  */`
- `CPSR_M_UND` = `0x0B	/* Undefined mode.  */`
- `CPSR_M_SYS` = `0x0F	/* System mode.  */`
- ... plus 5 additional macro definitions.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `"arm-acle-compat.h"`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
