# Research: sources/rust/library/core/src/ops/drop.rs

## Purpose

`drop.rs` defines the `Drop` lang-item trait, the user customization point for destructors. It documents how explicit `Drop::drop` fits into Rust's broader destruction model and adds an unstable pinned destructor hook for pin-projection ergonomics.

## Important APIs/Data Structures

- `Drop` const trait lang item.
- `Drop::drop(&mut self)`, the stable destructor hook called by compiler-generated drop glue.
- `Drop::pin_drop(self: Pin<&mut Self>)`, an unstable hook for types requiring pinned destruction.
- Default `drop` implementation that delegates to `pin_drop` with an unchecked pinned receiver.

## Control Flow

When a value is destroyed, the compiler first invokes the user `Drop::drop` implementation for the value, then runs generated drop glue for fields. If a type uses the unstable pinned destructor path, the default `drop` body constructs `Pin<&mut Self>` using `Pin::new_unchecked` and calls `pin_drop`. `pin_drop` has an empty default body, and types are expected to implement at most one of `drop` or `pin_drop`.

## Dependencies

The file depends on `crate::pin::Pin`. Semantically it depends on compiler drop glue generation, borrow checking drop-check analysis, `Copy`/`Drop` exclusivity, panic unwinding behavior, and lang-item recognition of the `Drop` trait.

## Integration Points

The compiler invokes this trait implicitly and prohibits direct user calls to `Drop::drop`. `core::mem::drop` consumes a value to trigger normal destruction. Pin-related APIs and `#[pin_v2]` integration use `pin_drop` to keep a value pinned until deallocation. Drop-check and borrow checking use the presence of `Drop` implementations to determine lifetime requirements.

## Risks

Destructor behavior is a core soundness boundary. Panicking in `drop` during unwinding can abort the program. Unsafe code that manually drops values must avoid double-drop and use-after-drop. The default `drop` implementation's unchecked pin construction is only valid because destruction keeps `self` pinned until drop completes; changing that contract would break pin-projection assumptions. Drop-check rules are subtle and intentionally not fully stable in all details.

## Test/Build Signals

Signals include compile-fail tests for direct `Drop::drop` calls, tests for `Copy` and `Drop` exclusivity, drop order tests for locals and fields, drop-check lifetime rejection tests, panic/unwind destructor behavior, and feature-gated tests for `pin_ergonomics` and `pin_drop`. Build signals include lang-item resolution and const trait gate behavior for `const_destruct`.
