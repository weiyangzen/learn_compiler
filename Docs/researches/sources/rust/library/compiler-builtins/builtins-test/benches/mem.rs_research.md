# Research: sources/rust/library/compiler-builtins/builtins-test/benches/mem.rs

## Purpose

This nightly `test`-crate benchmark compares compiler-builtins memory routines with Rust/library equivalents for memcpy, memset, memcmp, and memmove.

## Important APIs/Data Structures

The file imports `compiler_builtins::mem::{memcmp, memcpy, memmove, memset}` and uses `test::{Bencher, black_box}`. `AlignedVec` stores a `Vec<usize>` plus byte size and exposes aligned byte slices through unsafe `Deref`/`DerefMut`.

## Control Flow

Helper functions allocate aligned buffers, set `b.bytes`, and benchmark either safe Rust operations (`copy_from_slice`, loops, slice comparison, `copy_within`) or direct unsafe compiler-builtins memory calls. Many `#[bench]` functions instantiate these helpers for sizes 8 through 1 MiB and for aligned, offset, misaligned, and overlapping cases.

## Dependencies

The file requires `#![feature(test)]`, the unstable `test` crate, the compiler-builtins memory module, and standard `Vec`. Unsafe slice views depend on `AlignedVec` allocating enough storage for requested byte lengths.

## Integration Points

This is an older wall-time benchmark style alongside the newer Criterion/gungraun benchmark files. It directly exercises the memory functions exported by compiler-builtins internals and can be used to compare against Rust standard operations.

## Risks

The unsafe byte-slice projection must maintain alignment and length correctness. Some helper names are inverted from a user perspective: `*_builtin` often benchmarks Rust built-in/safe behavior while `*_rust` calls compiler-builtins routines. Benchmark results are subject to unstable `test` harness behavior and optimizer effects.

## Test/Build Signals

Successful bench compilation requires nightly and access to compiler-builtins internals. Runtime benchmark completion signals no obvious memory safety violation for the covered sizes, offsets, and overlaps, while timings provide coarse performance comparison.
