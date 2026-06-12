# Research: sources/newlib-cygwin/winsup/cygwin/tzcode/private.h

## Purpose
This header configures and supplies portability support for the tzdb/tzcode implementation. It defines feature defaults, type fallbacks, symbol renaming for alternate `time_t` builds, timezone API prototypes, arithmetic limit macros, gettext hooks, and calendar constants.

## Important APIs/data structures
- Feature/configuration macros include `TM_GMTOFF`, `TM_ZONE`, `STD_INSPIRED`, `HAVE_*`, `NETBSD_INSPIRED`, `USG_COMPAT`, `TZ_TIME_T`, and compatibility errno defaults.
- Symbol-renaming macros can redirect `localtime`, `mktime`, `tzset`, `timezone_t`, `timegm`, `time2posix`, and related APIs when `time_tz`, alternate epochs, or reserved standard identifiers are in use.
- Type fallbacks define `int_fast64_t`, `int_fast32_t`, `intmax_t`, `uint_fast64_t`, and `uintmax_t` when system headers do not.
- API declarations cover core time functions, NetBSD-inspired timezone functions (`timezone_t`, `localtime_rz`, `mktime_z`, `tzalloc`, `tzfree`), and STD-inspired helpers (`tzsetwall`, `offtime`, `timegm`, `timelocal`, `timeoff`, `time2posix`, `posix2time`).
- Utility macros include `TYPE_BIT`, `TYPE_SIGNED`, `TWOS_COMPLEMENT`, `TIME_T_MIN`, `TIME_T_MAX`, `INT_STRLEN_MAXIMUM`, `INITIALIZE`, `_`, and calendar constants such as `SECSPERDAY`, `MONSPERYEAR`, `EPOCH_YEAR`, and `isleap`.

## Control flow
- The header first establishes defaults, then includes platform headers in a controlled order, temporarily renaming NetBSD-like symbols around `<time.h>` on non-NetBSD platforms.
- It derives integer and `time_t` limits from available compiler/system features.
- Conditional blocks expose or hide declarations based on `TZ_TIME_T`, POSIX declaration availability, `NETBSD_INSPIRED`, and `STD_INSPIRED`.
- No runtime control flow exists except the small `sys_time` wrapper when `TZ_TIME_T` and `LOCALTIME_IMPLEMENTATION` are enabled.

## Dependencies
- Includes optional `nbtool_config.h`, then standard headers such as `<time.h>`, `<sys/types.h>`, `<string.h>`, `<limits.h>`, `<stdlib.h>`, `<errno.h>`, `<stdint.h>`, `<inttypes.h>`, `<unistd.h>`, and optionally `<libintl.h>`.
- Depends on compiler feature macros including `__GNUC__`, `__STDC_VERSION__`, `__GLIBC__`, and platform macros for tm extension inference.

## Integration points
- Used by `localtime.c`, `localtime_wrapper.c`, and other tzcode tools to normalize platform differences.
- Cygwin wrapper overrides selected macros before including this header, particularly `HAVE_POSIX_DECLS`, `USG_COMPAT`, and lock-related behavior in the implementation file.
- Provides the `timezone_t` and function prototypes consumed by NetBSD-inspired localtime APIs.

## Risks
- Macro order is critical; including system headers before/after renaming blocks incorrectly can create ABI or prototype conflicts.
- Fallback typedefs and limits must match the compiler ABI. Wrong assumptions about integer width or signedness can break time arithmetic.
- The header duplicates calendar constants also present in `tzfile.h`; divergent definitions would be dangerous.
- Symbol renaming under `TZ_TIME_T` is broad and can affect all subsequent code in a translation unit.

## Test/build signals
- Build should exercise normal Cygwin wrapper inclusion, host-tool builds with `HAVE_NBTOOL_CONFIG_H`, and alternate feature macro combinations.
- Compile-time tests should cover presence/absence of C99 headers, `_Generic`, `TM_GMTOFF`/`TM_ZONE`, gettext disabled/enabled, and `time_t` limit macros.
- Runtime behavior is indirect and should be validated through `localtime.c` tests for boundary timestamps and symbol availability.
