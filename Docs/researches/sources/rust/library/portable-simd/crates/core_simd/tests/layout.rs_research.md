# Research: sources/rust/library/portable-simd/crates/core_simd/tests/layout.rs

## Purpose
Checks that `Simd<T, LANES>` has the same size as `[T; LANES]` for scalar and pointer element types.

## Important APIs/Data Structures
Defines `layout_tests!`, which generates modules for integer, float, `*mut ()`, and `*const ()` element types. Each generated test compares `size_of::<Simd<T, LANES>>()` with `size_of::<[T; LANES]>()`.

## Control Flow
The macro emits one `no_padding` const-generic test per element type, then `test_helpers::test_lanes!` expands that test over configured lane counts.

## Dependencies
Depends on portable SIMD, `core::mem::size_of`, and `test_helpers` lane expansion.

## Integration Points
Protects the layout assumption used by `vector.rs` conversions, byte operations, and safe array round-trips: SIMD values may be over-aligned but should not be larger than their equivalent arrays.

## Risks
Any compiler layout change for `repr(simd, packed)` or non-power-of-two vectors can break this invariant. The test checks size, not alignment or reference interchangeability, so it complements but does not replace safety review of layout-sensitive code.

## Test/Build Signals
A failure identifies an element type and lane count where SIMD size diverges from array size, which would be a high-priority signal for conversion and memory API safety.
