# Research: sources/rust/library/coretests/tests/num/mod.rs

## Purpose
This is the top-level numeric test module for `coretests`. It wires integer, unsigned integer, floating-point, parsing, conversion, arithmetic, wrapping, and niche-number submodules into one test surface and adds shared helpers for generic arithmetic and parse-error assertions.

## Important APIs/Data Structures
The file imports `IntErrorKind`, `ParseIntError`, `TryFromIntError`, `can_not_overflow`, arithmetic traits, `FromStr`, and floating helpers `assert_biteq` and `float_test`. Local macros `cfg_block!`, `assume_usize_width!`, and `test_impl_from!` generate cfg-gated and conversion tests. `test_num<T>` checks trait-method arithmetic against operator syntax, while `test_parse<T>` normalizes `ParseIntError` to `IntErrorKind`.

## Control Flow
The module declarations pull in the rest of numeric coverage. Direct tests cover string-radix overflow, invalid radix panic, positive/negative parse overflow, `can_not_overflow`, leading plus signs, invalid and empty input, const parsing, `From` conversions, `TryFrom` conversions, bool conversions, float widening, and pointer-width-specific integer conversions.

## Dependencies
It depends on `core::num`, `core::ops`, `core::str`, libc `ldexp` for float scaling helpers, and sibling modules including `int_macros`, `uint_macros`, `floats`, `nan`, `niche_types`, `ops`, and `wrapping`.

## Integration Points
Unsigned leaf modules invoke `uint_module!` from this module tree; signed modules use `int_macros`. `test_num` is shared by integer-type macro suites. Pointer-width cfg blocks integrate with target-specific CI coverage.

## Risks
Many tests encode exact overflow categories and assume `usize`/`isize` are 16, 32, or 64 bits. Changes to parse diagnostics, const parsing, target pointer widths, or conversion stabilization can break this file broadly.

## Test/Build Signals
Successful `coretests` execution confirms generated conversion matrices compile and pass. The `from_ascii_radix_panic` test must panic with the exact radix message, and the compile-time parse block must const-evaluate.
