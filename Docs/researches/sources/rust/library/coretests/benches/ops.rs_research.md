# Research: sources/rust/library/coretests/benches/ops.rs

## Purpose

Benchmarks overhead related to constructing and dropping a value with a destructor.

## Important APIs and Data Structures

Important items are `HasDtor`, its empty `Drop` implementation, and `alloc_obj_with_dtor`.

## Control Flow

The benchmark repeatedly creates a `HasDtor { _x: 10 }` value inside `Bencher::iter`, allowing the destructor to run at the end of each iteration expression.

## Dependencies

Depends on `core::ops::*` and `test::Bencher`; the wildcard ops import is not directly used by the visible code.

## Integration Points

Loaded by `benches/lib.rs` as the `ops` benchmark module.

## Risks

The benchmark body is extremely small, so harness overhead and optimizer behavior can dominate. The empty destructor may be optimized differently across compiler versions.

## Test and Build Signals

Build signal is successful `Drop` implementation and `#[bench]` compilation. Runtime signal is timing for `alloc_obj_with_dtor`.
