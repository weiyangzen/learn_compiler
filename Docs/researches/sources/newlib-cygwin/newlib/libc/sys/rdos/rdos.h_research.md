# Research: sources/newlib-cygwin/newlib/libc/sys/rdos/rdos.h

## Purpose
Provides RTEMS/Newlib compatibility declarations for consumers of this header. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 345 lines / 15585 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_RDOS_H`
- `FILE_ATTRIBUTE_READONLY` = `0x1`
- `FILE_ATTRIBUTE_HIDDEN` = `0x2`
- `FILE_ATTRIBUTE_SYSTEM` = `0x4`
- `FILE_ATTRIBUTE_DIRECTORY` = `0x10`
- `FILE_ATTRIBUTE_ARCHIVE` = `0x20`
- `FILE_ATTRIBUTE_NORMAL` = `0x80`
- `LGOP_NULL` = `0`
- `LGOP_NONE` = `1`
- `LGOP_OR` = `2`
- `LGOP_AND` = `3`
- `LGOP_XOR` = `4`
- `LGOP_INVERT` = `5`
- `LGOP_INVERT_OR` = `6`
- ... plus 11 additional macro definitions.

Visible structures:
- `ThreadState`

Visible function declarations:
- `RdosSwapShort`
- `RdosSwapLong`
- `RdosSetTextMode`
- `RdosSetVideoMode`
- `RdosSetClipRect`
- `RdosClearClipRect`
- `RdosSetDrawColor`
- `RdosSetLGOP`
- `RdosSetHollowStyle`
- `RdosSetFilledStyle`
- `RdosOpenFont`
- `RdosCloseFont`
- `RdosGetStringMetrics`
- `RdosSetFont`
- ... plus 228 more visible entries in the file.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
The file has no C preprocessor include dependencies visible in the listed source.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
