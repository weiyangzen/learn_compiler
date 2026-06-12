# Research: sources/musl/include/tgmath.h

## Purpose
This header provides musl's public type-generic math macro dispatch layer. It is a compile-time ABI surface rather than executable code: consumers include it to obtain constants, type declarations, structure layouts, and function prototypes that must match Linux/POSIX expectations for `tgmath`-related calls.

## Important APIs/Data Structures
- Exported function-like APIs/prototypes: none detected in this file.
- Public macros/constants include: `_TGMATH_H`, `acos(x)`, `acosh(x)`, `asin(x)`, `asinh(x)`, `atan(x)`, `atan2(x,y)`, `atanh(x)`, `carg(x)`, `cbrt(x)`, `ceil(x)`, `cimag(x)`, `conj(x)`, `copysign(x,y)`, `cos(x)`, `cosh(x)`, `cproj(x)`, `creal(x)`, `erf(x)`, `erfc(x)`, `exp(x)`, `exp2(x)`, `expm1(x)`, `fabs(x)`, and 37 more.
- Structured types referenced or declared here: none detected in this file.

## Control Flow
There is no runtime control flow in this header. The effective flow is preprocessor-driven: include guards prevent repeated expansion, feature-test macros select optional names, and included `bits/*` or sibling headers provide architecture-specific values before the public declarations are exposed.

## Dependencies
- Direct includes: `<math.h>`, `<complex.h>`.
- No architecture-specific `bits/` include was detected, so this file primarily defines portable constants/prototypes directly or forwards to a standard sibling header.

## Integration Points
- User programs include `sources/musl/include/tgmath.h` directly or indirectly through a higher-level POSIX header to compile against musl's type-generic math macro dispatch layer.
- The declared calls and constants must match implementations elsewhere in libc and Linux kernel syscall ABI expectations.

## Risks
- Numeric constants and structure layouts are ABI contracts. A mismatch with Linux kernel headers or POSIX names can silently break ioctl/syscall arguments, binary compatibility, or downstream feature detection.
- Feature-test macro guards can produce missing-name failures when consumers compile without the expected standards profile.
- Headers that forward to architecture `bits/` files need cross-architecture coverage because each backend owns part of the contract.

## Test/Build Signals
- Primary build signal: this header should compile when included alone and when included after related POSIX/Linux headers, without duplicate type definitions or missing prerequisites.
- ABI signal: compile-time checks for macro values, `sizeof`/`offsetof` of exposed structures, and prototype compatibility should match musl expectations for the target architecture.
- Integration signal: libc conformance suites should include this header under baseline, `_GNU_SOURCE`, and C++ modes where applicable.
