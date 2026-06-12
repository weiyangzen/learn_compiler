# Research: sources/musl/include/sys/acct.h

## Purpose
Defines process accounting records, compaction helpers, and accounting flag constants. The file has 72 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `comp_t`. Public records/enums include `acct`, `acct_v3`. Function declarations include `acct`. Representative object-like macros/constants include `ACCT_COMM`, `AFORK`, `ASU`, `ACORE`, `AXSIG`, `AHZ`. Function-like macros include `ACCT_BYTEORDER`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `time.h`, `stdint.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `features.h`, `time.h`, `stdint.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/sys/acct.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
