# Research: sources/rust/src/tools/miri/bench-cargo-miri/slice-get-unchecked/src/main.rs

## Purpose

This benchmark repeatedly reads a slice with `get_unchecked` to exercise Miri's handling of unsafe bounds-elided indexing.

## Important APIs and Data Structures

Important APIs are `Vec::from` via `vec![0u8; 4096]`, `x.len()`, and unsafe `slice::get_unchecked` followed by dereference.

## Control Flow

`main` creates a 4096-byte vector, initializes `i` to zero, loops while `i < x.len()`, unsafely reads `x[i]` through `get_unchecked`, then increments `i`.

## Dependencies

It depends only on standard `Vec` and slice APIs. The unsafe block relies on the surrounding loop condition for safety.

## Integration Points

The file integrates with cargo-miri benchmarks and with Miri's unsafe memory access validation, provenance tracking, and performance when repeatedly dereferencing unchecked slice pointers.

## Risks

Any change to loop bounds can make the unsafe access undefined behavior. The benchmark is intentionally stripped down, so adding observable work can blur the original regression signal.

## Test and Build Signals

Signals are successful execution under Miri without UB diagnostics. `cargo run --locked` and `./miri bench` should both complete.
