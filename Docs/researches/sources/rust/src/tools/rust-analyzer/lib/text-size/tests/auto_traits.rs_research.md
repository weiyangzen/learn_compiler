# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/tests/auto_traits.rs

## Purpose
This test asserts trait and auto-trait guarantees for `TextSize` and `TextRange`.

## Important APIs/Data Structures
It uses `static_assertions::assert_impl_all!` to check `Send`, `Sync`, `Unpin`, unwind-safety traits, and common traits such as `Copy`, `Debug`, `Default`, `Hash`, `Ord`, and `Eq`.

## Control Flow
The assertions run at compile time. If an implementation or field change invalidates a guarantee, the test target fails to compile.

## Dependencies
The file depends on `static_assertions`, selected standard traits, and `text_size::*`.

## Integration Points
This protects the public contract of the crate's two primary types.

## Risks
Adding non-copy fields or interior mutability to either type will break these guarantees. That would be a public API regression for downstream crates relying on cheap value semantics.

## Test/Build Signals
Run with `cargo test -p text-size`. Compile failure here is the signal; there is no runtime assertion body.
