# Research: sources/valgrind/m4/std-gnu11.m4

## Purpose
This m4 file backports and customizes Autoconf logic so generated configure scripts prefer GNU C11 and C++11 feature modes on systems that may not have newer Autoconf. It is guarded so Autoconf 2.70 or a newer `std-gnu23` implementation can supersede it.

## Important APIs/Data Structures
The file defines or replaces Autoconf macros including `AC_PROG_CC`, `AC_PROG_CXX`, `_AC_C_STD_TRY`, `_AC_C_C99_TEST_HEADER`, `_AC_C_C99_TEST_BODY`, `_AC_PROG_CC_C99`, `_AC_PROG_CC_C11`, `AC_C_PROTOTYPES`, `_AC_CXX_STD_TRY`, `_AC_CXX_CXX98_TEST_HEADER`, `_AC_CXX_CXX98_TEST_BODY`, `_AC_CXX_CXX11_TEST_HEADER`, `_AC_CXX_CXX11_TEST_BODY`, `_AC_PROG_CXX_CXX98`, and `_AC_PROG_CXX_CXX11`. It uses compile probes containing C99, C11, C++98, and C++11 features.

## Control Flow
m4 conditionals first skip the implementation when `_AC_C_C23_OPTIONS` exists, then skip for Autoconf 2.70 or later. During configure generation, `AC_PROG_CC` and `AC_PROG_CXX` search for compilers, identify GNU mode, choose debug flags, then try standard-enabling options in priority order. The standard test helpers compile probe programs and append the successful option to `CC` or `CXX`.

## Dependencies
It depends on Autoconf m4 primitives such as `AC_DEFUN`, `AC_LANG_PUSH`, `AC_CHECK_TOOL`, `AC_CACHE_VAL`, `AC_LANG_CONFTEST`, `_AC_COMPILE_IFELSE`, `AS_IF`, and many internal `_AC_*` helpers. It is intentionally tied to Autoconf's internal macro API.

## Integration Points
Valgrind's configure generation uses this macro file to obtain compilers that accept the needed C/C++ dialect features. It affects build configuration globally, not a single tool.

## Risks
This file overrides fundamental Autoconf macros, so incompatibility with newer Autoconf internals can break configure generation. Internal macro names are not a stable public API. Probe programs must remain portable enough to distinguish standard support without failing due to unrelated compiler quirks.

## Test/Build Signals
Regenerating `configure` with the supported Autoconf versions is the strongest signal. Running `./configure` with GCC, Clang, and non-GNU compilers should report appropriate C11/C++11 options and produce usable `CC`/`CXX` settings.
