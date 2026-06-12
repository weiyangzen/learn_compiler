# Research: sources/rust/compiler/rustc_middle/src/ty/consts/int.rs

## Purpose

`ty/consts/int.rs` defines scalar integer storage and formatting for constants. It stores raw bytes with target sizes and provides conversions to and from Rust integer, bool, char, float, atomic-ordering, and SIMD-alignment values.

## Important APIs/Data Structures

`ConstInt` is a printing wrapper around `ScalarInt` with signed and pointer-sized flags. `AtomicOrdering` and `SimdAlign` mirror compiler-side intrinsic enum values. `ScalarInt` is a packed `u128` plus nonzero byte size. Public methods construct null/truncated/checked integers, query size/nullness, extract bits, convert to unsigned/signed integer widths, target pointer-sized integers, bool, atomic ordering, SIMD alignment, APFloat values, and unchecked bits. Conversion impls cover unsigned, signed, bool, char, `std::cmp::Ordering`, and APFloat `Half`, `Single`, `Double`, and `Quad`.

## Control Flow

Constructors truncate or reject values based on `Size`. `check_data` debug-asserts that stored data fits the recorded size while avoiding unaligned references to packed fields. Encoding writes the byte size followed by little-endian used bytes; decoding reconstructs the padded `u128`. Numeric extraction first validates the requested size, then returns unsigned bits or sign-extended signed values. Formatting prints integers with width-sensitive suffixes or min/max constants where appropriate.

## Dependencies

The module depends on ABI `Size`, APFloat types, stable hashing, serialization traits, nonzero integers, formatting, and `TyCtxt` for target pointer size.

## Integration Points

`ScalarInt` is used by valtrees, constants, pattern range comparisons, MIR interpretation scalars, literal lowering, enum discriminants, and diagnostics. Atomic ordering and SIMD alignment conversions support intrinsic interpretation.

## Risks

`ScalarInt` is packed, so implementations must not take references to fields; the file uses copy blocks to avoid UB. Wrong size handling can produce incorrect target-dependent behavior. Host/target assumptions for `Ordering` and intrinsic enum discriminants must remain valid. Float conversions trust APFloat bit widths.

## Test/Build Signals

Build signals include serialization, stable hashing, and constant evaluation compiling under packed-field restrictions. Test signals should cover integer truncation and overflow, signed sign-extension, target usize/isize sizes, bool validation, char validation, min/max formatting, endian-stable encoding, APFloat bit round trips, atomic ordering values, and SIMD alignment values.
