# Research: sources/musl/arch/loongarch64/bits/float.h

## Purpose
This 16-line musl header for the `loongarch64` port, publishes target floating-point radix, mantissa, exponent, and precision limits consumed by the public float.h interface. It belongs to the compiler/public numeric limits surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `FLT_EVAL_METHOD`
- `LDBL_TRUE_MIN`
- `LDBL_MIN`
- `LDBL_MAX`
- `LDBL_EPSILON`
- `LDBL_MANT_DIG`
- `LDBL_MIN_EXP`
- `LDBL_MAX_EXP`
- `LDBL_DIG`
- `LDBL_MIN_10_EXP`
- `LDBL_MAX_10_EXP`
- `DECIMAL_DIG`
- No named structs or typedefs are declared in this file.

Key extracted surface: macros/constants: `FLT_EVAL_METHOD`, `LDBL_TRUE_MIN`, `LDBL_MIN`, `LDBL_MAX`, `LDBL_EPSILON`, `LDBL_MANT_DIG`, `LDBL_MIN_EXP`, `LDBL_MAX_EXP`, `LDBL_DIG`, `LDBL_MIN_10_EXP`, `LDBL_MAX_10_EXP`, `DECIMAL_DIG`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/loongarch64` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with float.h inclusion and math configuration. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
