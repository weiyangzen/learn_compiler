# Research: sources/musl/include/resolv.h

## Purpose
Declares resolver state, DNS packet helper macros, answer parsing helpers, and resolver configuration entry points. The file has 142 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `_ext`. Public records/enums include `__res_state`, `res_sym`. Function declarations include `res_init`, `res_query`, `res_querydomain`, `res_search`, `res_mkquery`, `res_send`, `dn_comp`, `dn_expand`, `dn_skipname`. Representative object-like macros/constants include `MAXNS`, `MAXDFLSRCH`, `MAXDNSRCH`, `LOCALDOMAINPARTS`, `RES_TIMEOUT`, `MAXRESOLVSORT`, `RES_MAXNDOTS`, `RES_MAXRETRANS`, `RES_MAXRETRY`, `RES_DFLRETRY`, `RES_MAXTIME`, `nsaddr`, `RES_F_VC`, `RES_F_CONN`, `RES_F_EDNS0ERR`, `RES_EXHAUSTIVE`, `RES_INIT`, `RES_DEBUG`, `RES_AAONLY`, `RES_USEVC`, plus 8 more. Function-like macros include `RES_DEFAULT`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `arpa/nameser.h`, `netinet/in.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `arpa/nameser.h`, `netinet/in.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/resolv.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
