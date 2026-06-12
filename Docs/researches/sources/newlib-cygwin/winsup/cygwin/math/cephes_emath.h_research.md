# Research: sources/newlib-cygwin/winsup/cygwin/math/cephes_emath.h

## Purpose
Declares and inlines support machinery for Cephes extended-precision arithmetic represented as arrays of 16-bit words.

## Important APIs/Data Structures
Defines representation sizes (`NE`, `NI`, `E`, `M`, `NBITS`, `NDEC`, `EXONE`), classification helpers (`__eisneg`, `__eisinf`, `__eisnan`, `__eiszero`, `__eiis*`), movement/clear helpers (`__emov`, `__emovz`, `__eclear`, `__ecleaz*`), sign/shift helpers, and NaN/infinity constructors.

## Control Flow
After environment macros and includes, the header establishes the word-array layout, declares inline helpers, then implements small operations for moving, zeroing, sign toggling, shifting, and constructing special values.

## Dependencies
Depends on standard C headers and compiler support for inline functions and `__builtin_alloca`. It is paired with `cephes_emath.c` for non-inline multiword arithmetic.

## Integration Points
Consumers of the extended arithmetic engine include conversion, comparison, normalization, and arithmetic routines implemented in `cephes_emath.c`.

## Risks
The representation is endian- and layout-sensitive. Off-by-one word indexing can corrupt signs, exponents, NaNs, or infinities across every extended operation.

## Test/Build Signals
Build with the matching C file, then verify conversions and arithmetic for zero, subnormal, normal, infinity, NaN, carry, borrow, and rounding cases.
