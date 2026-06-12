# Research: sources/musl/include/stdlib.h

## Purpose
Declares conversion, allocation, process termination, environment, random, sorting/searching, multibyte, process-control, and GNU/POSIX utility APIs. The file has 179 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `div_t`, `ldiv_t`, `lldiv_t`. Function declarations include `atoi`, `atol`, `atoll`, `atof`, `strtof`, `strtod`, `strtold`, `strtol`, `strtoul`, `strtoll`, `strtoull`, `rand`, `srand`, `malloc`, `calloc`, `realloc`, `free`, `aligned_alloc`, plus 69 more. Representative object-like macros/constants include `NULL`, `EXIT_FAILURE`, `EXIT_SUCCESS`, `WNOHANG`, `WUNTRACED`, `mkstemp64`, `mkostemp64`, `mkstemps64`, `mkostemps64`. Function-like macros include `NULL`, `MB_CUR_MAX`, `RAND_MAX`, `WEXITSTATUS`, `WTERMSIG`, `WSTOPSIG`, `WIFEXITED`, `WIFSTOPPED`, `WIFSIGNALED`, `WCOREDUMP`, `WIFCONTINUED`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`, `alloca.h`. `bits/alltypes.h` type requests: `size_t`, `wchar_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `_LARGEFILE64_SOURCE`, `__cplusplus`.

## Integration Points
Integrates libc allocation, conversion, process, environment, random, PTY, and process-control implementations behind one utility header.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stdlib.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
