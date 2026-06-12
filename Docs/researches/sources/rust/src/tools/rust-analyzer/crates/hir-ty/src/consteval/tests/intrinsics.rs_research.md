# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/consteval/tests/intrinsics.rs

## Purpose

This file extends the consteval test suite with Rust intrinsic coverage. It verifies that MIR interpretation handles compiler intrinsics, allocation hooks, atomics, pointer arithmetic, memory copying/writing, bit operations, floating-point intrinsics, drop analysis, discriminants, and simple SIMD operations.

## Important APIs/Data Structures

- The file imports `super::*`, so it reuses `check_number`, `check_str`, `check_fail`, and fixture evaluation helpers from `consteval/tests.rs`.
- Test fixtures declare intrinsic functions with `#[rustc_intrinsic]` and, for allocator tests, extern functions tagged with rustc allocator attributes.
- Assertions are mostly byte/number comparisons against Rust standard-library computations or manually calculated constants.

## Control Flow

Each test defines the intrinsic signatures needed for the fixture, evaluates `const GOAL`, and compares the result. Coverage includes `size_of`, `size_of_val`, `align_of_val`, `type_name`, `transmute`, copy/volatile reads, `const_eval_select`, wrapping/saturating/overflowing arithmetic, pointer offset computations, allocator/reallocator behavior, `needs_drop`, `discriminant_value`, branch prediction intrinsics, floating-point math, atomic operations, pointer `offset`/`arith_offset`, `copy_nonoverlapping`, `copy`, `write_bytes`, `write_via_move`, population/leading/trailing zero counts, rotations, and SIMD bitmask/comparison.

## Dependencies

The file depends on the parent consteval test harness, `minicore` fixture capabilities requested per test, MIR intrinsic lowering/evaluation support, memory-map behavior, target layout, and rustc attribute recognition for intrinsic and allocator declarations.

## Integration Points

These tests connect consteval to lower-level MIR interpreter intrinsic hooks. They also exercise type layout, DST metadata, vtables/dyn traits, atomic operation semantics in const interpretation, allocator memory management, and simulated SIMD tuple-struct handling.

## Risks

Intrinsic signatures in fixtures must match what the interpreter expects; mismatches can test type errors rather than intrinsic behavior. Some tests use unsafe pointer casts and manual addresses, making them sensitive to allocation layout and pointer-size assumptions. Atomic and allocator tests approximate runtime behavior in a const interpreter, so semantic drift from rustc intrinsics should be watched. The floating-point tests depend on host/library computations used to form expected bit patterns.

## Test/Build Signals

Run `cargo test -p hir-ty consteval::tests::intrinsics` or the broader consteval suite. Failures identify gaps in intrinsic dispatch, layout calculation, MIR memory operations, or fixture-provided lang items.
