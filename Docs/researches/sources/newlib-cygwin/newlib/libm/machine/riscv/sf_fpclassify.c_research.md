# Research: sources/newlib-cygwin/newlib/libm/machine/riscv/sf_fpclassify.c

## Purpose
This file implements `fpclassify` for single-precision RISC-V values using hardware classification when available. It keeps the public libm symbol compatible with the generic newlib implementation while using machine instructions for the RISC-V target cases the preprocessor accepts.

## Important APIs/Data Structures
The file defines `__fpclassifyf` and includes `<math.h>`, `"riscv_math.h"`, `"riscv_math.h"`, `"../../common/sf_fpclassify.c"`. The primary data path is scalar `float` input/output, plus integer return types for conversion or predicate functions. RISC-V class masks from `riscv_math.h` are used when the function classifies inputs.

## Control Flow
Compilation first checks the RISC-V hard-float capability, commonly requiring RISC-V hard-float. In the optimized branch, the function moves operands through inline assembly and returns the hardware result or a mask-derived predicate. If the required capability is absent, the file includes `../../common/sf_fpclassify.c` as its fallback implementation.

## Dependencies
The source depends on `<math.h>` for the public function contract and on `riscv_math.h` for feature tests and classification constants. Its machine dependency is inline assembly: classifies floating-point values into IEEE categories.

## Integration Points
This is one member of the RISC-V machine libm override set. It integrates with the common libm tree through the fallback include and with callers through the standard C math symbol `__fpclassifyf`.

## Risks
Architecture guards must match the actual ABI and instruction availability. Double-precision files are especially sensitive to `__RISCV_HARD_FLOAT >= 64`; compiling an optimized path on an F-only target would be invalid, while taking the fallback path can change performance and, for edge cases, observable exception behavior. NaN, signed-zero, and rounding-mode behavior should be checked against the generic implementation.

## Test/Build Signals
Build signals include successful RISC-V hard-float and fallback compilation. Runtime signals should compare this symbol against generic libm over ordinary values, signed zero, infinities, quiet/signaling NaNs where applicable, subnormals, and rounding-sensitive conversion boundaries.
