# Research: sources/newlib-cygwin/newlib/libm/ld/fpmath.h

## Purpose
This header provides format-specific long-double layout selection for fdlibm-style code. It is part of the private support layer used by `newlib/libm/ld` sources rather than a public application header.

## Important APIs/Data Structures
Important macros, typedefs, constants, and declarations include `_FPMATH_H_`, `_IEEE_WORD_ORDER`, `DBL_MANH_SIZE`, `DBL_MANL_SIZE`, `IEEEf2bits`, `IEEEd2bits`. It includes `<sys/endian.h>`, `"machine/_fpmath.h"` and selects implementation details with preprocessor conditionals.

## Control Flow
There is no runtime control flow. Compile-time branches choose byte order, ARM word order, 80-bit versus 128-bit long-double support, and helper definitions appropriate to the target format.

## Dependencies
The header depends on target headers such as `<machine/endian.h>`, `<sys/types.h>`, `<float.h>`, or neighboring `ld80`/`ld128` headers depending on the file. Consumers depend on its macros to inspect and modify IEEE floating-point representations safely.

## Integration Points
It is included by long-double math functions throughout `newlib/libm/ld`. It forms the private contract for bit extraction, insertion, polynomial coefficients, and kernel declarations used by fdlibm-derived algorithms.

## Risks
Incorrect format detection or word-order definitions can break every dependent long-double function. These headers also use representation-specific unions and macros, so portability depends on keeping them aligned with target ABI choices.

## Test/Build Signals
Build signals are successful compilation on targets with supported `LDBL_MANT_DIG` and endian settings. Numerical test suites for inverse trig, exponential, rounding, and nextafter-style functions provide indirect validation of these private definitions.
