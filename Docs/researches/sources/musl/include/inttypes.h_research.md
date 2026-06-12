# Research: sources/musl/include/inttypes.h

## Purpose
Provides C99 integer format/scan macros, `imaxdiv_t`, and maximum-width integer conversion arithmetic APIs. The file has 229 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `imaxdiv_t`. Function declarations include `imaxabs`, `imaxdiv`, `strtoimax`, `strtoumax`, `wcstoimax`, `wcstoumax`. Representative object-like macros/constants include `PRId8`, `PRId16`, `PRId32`, `PRId64`, `PRIdLEAST8`, `PRIdLEAST16`, `PRIdLEAST32`, `PRIdLEAST64`, `PRIdFAST8`, `PRIdFAST16`, `PRIdFAST32`, `PRIdFAST64`, `PRIi8`, `PRIi16`, `PRIi32`, `PRIi64`, `PRIiLEAST8`, `PRIiLEAST16`, `PRIiLEAST32`, `PRIiLEAST64`, plus 8 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile. Several macros perform compile-time dispatch or expression rewriting rather than calling through an out-of-line function.

## Dependencies
Direct includes: `features.h`, `stdint.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `wchar_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `features.h`, `stdint.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/inttypes.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
