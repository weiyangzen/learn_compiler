# Research: sources/newlib-cygwin/newlib/libc/include/fastmath.h

## Purpose
This header exposes machine-specific fast math declarations or macros alongside standard math declarations.

## Important APIs/data structures
It includes `math.h` and `machine/fastmath.h` inside an extern "C" block for C++ compatibility. It defines only the include guard `_FASTMATH_H_` itself.

## Control flow
There is no runtime flow. The header delegates all substantive API content to `machine/fastmath.h`.

## Dependencies
It depends on `math.h` and the target-specific `machine/fastmath.h`.

## Integration points
Applications or libc internals can include this header for optimized math helpers where a target supplies them.

## Risks
API availability is target-dependent. Code that assumes specific fastmath symbols without checking the machine header may not be portable.

## Test/build signals
Build tests should include this header on every supported target. Math tests should be target-specific because behavior comes from `machine/fastmath.h`.
