# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfprintf.c

## Purpose
Implements the compact nano `vfprintf` engine and related stream/string formatting entry points.

## Important APIs/Data Structures
Key APIs include `__ssputs_r`, `__ssprint_r`, `__sprint_r`, `__sfputc_r`, `__sfputs_r`, `VFPRINTF`, `_VFPRINTF_R`, `vfiprintf`, `_vfiprintf_r`, and string-only aliases such as `_svfprintf_r`. The central state is `struct _prt_data_t` from `nano-vfprintf_local.h` plus `FILE` buffer fields.

## Control Flow
The main formatter initializes stdio, locks the stream when needed, walks literal text and `%` conversions, updates flags/width/precision/length modifiers, then dispatches to `_printf_i` for integer/string conversions or weak `_printf_float` for floating conversions. Output is abstracted through callbacks so normal streams use `__sfvwrite_r` while string streams grow or bound memory buffers.

## Dependencies
Depends on `local.h`, `fvwrite.h`, `vfieeefp.h`, `nano-vfprintf_local.h`, reentrant allocation for asprintf-style buffers, and lock macros from `local.h`.

## Integration Points
This is the nano formatting core used by printf-family wrappers and by included string-only/integer-only variants. It bridges public API wrappers to the integer and optional floating conversion helpers.

## Risks
The callback abstraction must keep return counts, write failures, and string-buffer NUL termination consistent. Weak float support and C-file inclusion variants make symbol selection subtle. Buffer growth paths must avoid overflow and preserve errno on allocation failure.

## Test/Build Signals
Build signals include nano stdio configurations, string-only object variants, and no duplicate symbols. Runtime signals include printf/sprintf/snprintf/asprintf behavior, write-error propagation, return counts, and float omission/linking tests.
