# Research: sources/newlib-cygwin/newlib/libc/include/wchar.h

## Purpose
declares newlib wide-character conversion, string, memory, I/O, formatting, scanning, and locale-aware wide APIs.

## Important APIs/Data Structures
Structures observed: `tm`. Typedefs observed: `FILE`, `mbstate_t`, `va_list`. Function declarations observed: `_fgetwc_r`, `_fgetwc_unlocked_r`, `_fputwc_r`, `_fputwc_unlocked_r`, `_fputws_r`, `_fputws_unlocked_r`, `_fwide_r`, `_fwprintf_r`, `_fwscanf_r`, `_getwc_r`, `_getwc_unlocked_r`, `_getwchar_r`, `_getwchar_unlocked_r`, `_mbrtowc_r`, `_mbsnrtowcs_r`, `_mbsrtowcs_r`, `_putwc_r`, `_putwc_unlocked_r`, and 95 more. Macros/constants observed: `WCHAR_MAX`, `WCHAR_MIN`, `WEOF`, `_MBSTATE_T`, `_VA_LIST_DEFINED`, `_WCHAR_H_`, `__FILE_defined`, `__VALIST`, `__need_NULL`, `__need___va_list`, `__need_size_t`, `__need_wchar_t`, `__need_wint_t`, `getwc`, `getwc_unlocked`, `getwchar`, `getwchar_unlocked`, `putwc`, and 3 more.

## Control Flow
Control flow is compile-time only: include guards, feature-test macros, target conditionals, and prototype visibility decide which declarations are available to callers. Runtime behavior lives in implementation files outside this header.

## Dependencies
Observed includes: `<_ansi.h>`, `<ssp/wchar.h>`, `<stdarg.h>`, `<stddef.h>`, `<sys/_locale.h>`, `<sys/_types.h>`, `<sys/cdefs.h>`, `<sys/features.h>`, `<sys/reent.h>`, `<wctype.h>`. These provide base types, reentrancy types, locale handles, feature macros, and platform-specific declarations used by the prototypes.

## Integration Points
This header integrates wide-character code with stdio, locale, reentrancy, multibyte conversion state, and optional checked `ssp` wrappers.

## Risks
Because this file defines public ABI and feature visibility, changes can silently break source compatibility, hide declarations under the wrong feature macro, or mismatch platform-specific typedefs. Wrapper headers are especially risky if include guards or forwarding includes diverge from the system header they expose.

## Test/Build Signals
Build signals are header compilation and downstream libc/user tests that include `wchar.h` under multiple feature macro combinations. For this file, the source-level signal is 339 lines with includes/prototypes only, so failures usually surface as compile, ABI, or missing-declaration errors.
