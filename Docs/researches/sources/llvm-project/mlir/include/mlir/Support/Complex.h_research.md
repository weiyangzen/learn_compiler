# Research: sources/llvm-project/mlir/include/mlir/Support/Complex.h

## Purpose
This header defines MLIR's complex number support for non-floating scalar element types while preserving `std::complex` for floating-point types.

## Important APIs/Data Structures
`NonFloatComplex<T>` stores real and imaginary components of type `T` and mirrors much of the `std::complex` interface: constructors, `real`, `imag`, scalar and complex assignment, arithmetic operators, equality, and free `real`/`imag` helpers. `Complex<T>` aliases `std::complex<T>` for floating point types and `NonFloatComplex<T>` otherwise.

## Control Flow
Code using `Complex<T>` gets standard complex behavior for floats and constexpr-friendly arithmetic for integers or other non-floating scalar types. Conversion constructors use `is_copy_list_initializable` to decide whether conversions can be implicit or must be explicit to avoid narrowing.

## Dependencies
It depends on C++ `<complex>` and type traits.

## Integration Points
This supports MLIR attributes, constants, and AP/value utilities that need complex integers or other non-floating element types that `std::complex` does not handle portably in the desired way.

## Risks
Division uses the direct `(c*c + d*d)` denominator and may overflow or divide by zero for integral types. Conversion access to other template instantiations relies on compatible private member access. Behavior intentionally differs from `std::complex` for non-floats.

## Test/Build Signals
Tests should cover integer complex construction, narrowing explicitness, arithmetic, equality with scalar values, conversion to and from `std::complex`, and alias selection for floating and non-floating types.
