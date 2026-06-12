# Research: sources/newlib-cygwin/newlib/libc/sys/arm/swi.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 92 lines / 3066 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `SWI_WriteC` = `0x0`
- `SWI_Write0` = `0x2`
- `SWI_ReadC` = `0x4`
- `SWI_CLI` = `0x5`
- `SWI_GetEnv` = `0x10`
- `SWI_Exit` = `0x11`
- `SWI_EnterOS` = `0x16`
- `SWI_GetErrno` = `0x60`
- `SWI_Clock` = `0x61`
- `SWI_Time` = `0x63`
- `SWI_Remove` = `0x64`
- `SWI_Rename` = `0x65`
- `SWI_Open` = `0x66`
- `SWI_Close` = `0x68`
- ... plus 38 additional macro definitions.

Visible function declarations:
- `do_AngelSWI`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `"arm.h"`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
