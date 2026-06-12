# Research: sources/newlib-cygwin/newlib/libm/ld80/s_exp2l.c

## Purpose
Implements `exp2l(long double)` for Intel 80-bit long double using table reduction and a minimax polynomial, targeting sub-ulp base-2 exponentiation.

## Important APIs/Data Structures
Exports `exp2l`. Important data structures are `union IEEEl2bits`, `LD80C` constants, the `TBLBITS`/`TBLSIZE` table geometry, `BIAS`, volatile overflow/underflow sentinels, polynomial coefficients `P1` through `P6`, and the split high/low table for `2^(i/TBLSIZE)`.

## Control Flow
The function filters NaNs, infinities, overflow, underflow, and tiny inputs. Normal inputs are reduced to an integer exponent, table index, and small residual; the residual polynomial is evaluated, combined with the table entry, then scaled by a constructed power of two.

## Dependencies
Depends on `<sys/cdefs.h>`, `<float.h>`, `<stdint.h>`, `<ieeefp.h>`, `"../ld/fpmath.h"`, `"math.h"`, `"../ld/math_private.h"`. The implementation assumes Intel 80-bit `long double` layout and the ld math-private macros for bit access, exception behavior, and precision control.

## Integration Points
This is the public long-double `exp2l` entry point for the ld80 libm configuration and integrates with the shared FreeBSD/newlib long-double helper layer.

## Risks
Numerical correctness depends on exact table values, split constants, ld80 bit fields, and scaling thresholds. Regenerating coefficients or porting to another long-double ABI without matching changes would break accuracy.

## Test/Build Signals
Build signal is successful compilation in an ld80 libm target. Tests should compare against high-precision references for NaNs, infinities, signed zeros, subnormals, overflow/underflow thresholds, and table-boundary inputs.
