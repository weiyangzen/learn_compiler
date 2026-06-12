# Research: sources/newlib-cygwin/newlib/libc/sys/mmixware/sys/syscall.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 152 lines / 4918 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `SYS_halt` = `0`
- `SYS_Fopen` = `1`
- `SYS_Fclose` = `2`
- `SYS_Fread` = `3`
- `SYS_Fgets` = `4`
- `SYS_Fwrite` = `6`
- `SYS_Fseek` = `9`
- `SYS_Ftell` = `10`
- `N_MMIX_FILEHANDLES` = `32`
- `TRAP1i(FUN, ARG1)` = `\`
- `I3f(FUN, ARG1, N, ARGS)` = `\`
- `DO32(FUN, ARG1, ARGS)` = `\`
- `TRAP1f(FUN, ARG1)` = `\`
- `TRAP2f(FUN, ARG1, ARG2)` = `\`
- ... plus 4 additional macro definitions.

Visible function declarations:
- `I3f`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<stdio.h>`, `<string.h>`, `<unistd.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
