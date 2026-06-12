# Research: sources/musl/include/features.h

## Purpose
Normalizes feature-test macros so other musl headers expose the correct POSIX, XSI, BSD, GNU, LFS, and C-language surfaces. The file has 40 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Representative object-like macros/constants include `_GNU_SOURCE`, `_BSD_SOURCE`.

## Control Flow
There is no runtime control flow. Preprocessor control flow undefines or derives feature macros, enables defaults when no strict mode is requested, maps `_GNU_SOURCE`/`_BSD_SOURCE` to the wider musl surface, and defines `restrict` fallbacks for non-C99 compilation.

## Dependencies
Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `__cplusplus`.

## Integration Points
Included near the top of most public musl headers, so its macro normalization controls whether later declarations appear.

## Risks
Small macro changes can expose or hide declarations across the entire libc header set, causing source compatibility regressions that are hard to localize.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/features.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on.
