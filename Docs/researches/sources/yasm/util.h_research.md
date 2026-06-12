# Research: sources/yasm/util.h

## Purpose
`util.h` is a central Yasm utility header that normalizes platform headers, localization macros, compatibility function names, allocator hooks, queue support, bit-counting, power-of-two checks, and array-size helpers.

## Important APIs/Data Structures
- Config/platform includes handle GNU libc strict ANSI workarounds and optional `strings.h`.
- Localization macros `_()` and `N_()` map to gettext or identity behavior.
- Compatibility aliases include `yasm__mergesort`, `yasm__strsep`, and case-insensitive string compare selection.
- Optional dmalloc hooks map Yasm allocation APIs to dmalloc variants.
- `BitCount(d, s)` counts bits in an unsigned long through macro stages.
- `is_exp2(x)` checks power-of-two status, treating zero as true.
- `NELEMS(array)` returns static array element count.

## Control Flow
The file is preprocessor-driven. Compile-time feature macros select includes and aliases; runtime behavior comes only from macro expansion at call sites.

## Dependencies
It depends on generated `config.h` when available, `libyasm-stdint.h`, `libyasm/coretype.h`, and `libyasm/compat-queue.h`. Optional dependencies include locale/gettext and dmalloc headers.

## Integration Points
This is a broad utility include for Yasm C code outside the embedded re2c subset. It provides common portability and helper macros used across modules.

## Risks
Macros such as `is_exp2(x)` evaluate `x` more than once only through expression expansion concerns and treat zero as a power of two by design, which can surprise callers. Feature-selection branches must match configure results or symbols like `yasm__strcasecmp` may be missing.

## Test/Build Signals
Builds across POSIX, MinGW/DJGPP, gettext-enabled, and dmalloc-enabled configurations are the main signal. Unit tests for `BitCount`, `is_exp2`, and compatibility function aliases should cover edge cases.
