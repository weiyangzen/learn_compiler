# Research: sources/uclibc-ng/libm/k_standardl.c

## Purpose

This file implements long-double libm error-dispatch behavior for wrapper functions, parallel to the double standard handler.

## Important APIs and Data Structures

The main API is `long double __kernel_standard_l(long double x, long double y, int type)`. It uses `struct exception`, `<fenv.h>`, `<float.h>`, errno, and long-double constants/return values.

## Control Flow

It switches on wrapper error `type` codes, constructs an exception record, chooses a return value, optionally invokes `matherr`, raises or reflects floating exceptions where required, and sets `errno` under the configured library-version policy.

## Dependencies

It depends on `<math.h>`, `math_private.h`, `<fenv.h>`, `<float.h>`, `<errno.h>`, and build configuration controlling matherr/SVID behavior.

## Integration Points

Long-double wrappers use this file to expose historical libm error semantics while the underlying numerical kernels remain IEEE-oriented.

## Risks

Risks include long-double ABI variation, incorrect exception raising, and divergence from double/float type-code behavior. Platforms where long double equals double still need symbol and policy consistency.

## Test and Build Signals

Signals are long-double domain/range tests, errno/fenv exception checks, and builds across long-double formats supported by uClibc-ng.
