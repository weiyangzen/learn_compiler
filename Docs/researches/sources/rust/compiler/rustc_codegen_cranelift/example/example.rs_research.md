# Research: sources/rust/compiler/rustc_codegen_cranelift/example/example.rs

## Purpose

`example.rs` is a no-core library-style smoke test that covers many primitive MIR and ABI operations without depending on the full standard library.

## Important APIs/Data Structures

Important APIs/data include exported functions for arithmetic, calls, matches, pointer casts/comparisons, integer/float casts, arrays/slices, promoted constants, custom `FnOnce`/`FnMut` impls, unsized fields, intrinsics, and constants such as `ABC`.

## Control Flow

The file defines small independent functions rather than one runtime path. Test control flow comes from `tests.rs`, which compiles it as a library against `mini_core.rs`.

## Dependencies

Dependencies are nightly `no_core` and `unboxed_closures`, `extern crate mini_core`, lang items and intrinsics reexported from `mini_core`, and cg_clif's ability to lower no-core code.

## Integration Points

It is used in `NO_SYSROOT_SUITE` as `build.example` with crate type `lib`, providing broad compile-only coverage before a sysroot is available.

## Risks

Risks include missing intrinsic support, ABI bugs for tuples and by-ref arguments, pointer metadata issues, and no-core language-item drift.

## Test/Build Signals

Signals are successful `rustc-clif` compilation as a library in the no-sysroot suite; failures usually isolate basic codegen or mini-core compatibility.
