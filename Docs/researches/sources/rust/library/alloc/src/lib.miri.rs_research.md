# Research: sources/rust/library/alloc/src/lib.miri.rs

## Purpose

This is a tiny Miri bootstrap shim for `alloc`. Its comment points readers to bootstrap handling for `MIRI_REPLACE_LIBRS_IF_NOT_TEST`, indicating that it exists so Miri can replace or redirect the normal `lib.rs` during specific builds.

## Important APIs/Data Structures

- The crate is `#![no_std]`.
- It imports the real allocation crate with `extern crate alloc as realalloc`.
- It publicly re-exports everything from `realalloc` via `pub use realalloc::*`.

## Control Flow

There is no runtime control flow. At compile time, this file creates a no-std crate wrapper that forwards the full public surface of the real `alloc` crate.

## Dependencies

- Depends on an externally available `alloc` crate under the alias `realalloc`.
- Depends on bootstrap/Miri build configuration to select this file when appropriate.

## Integration Points

- Integrates with Rust bootstrap and Miri rather than ordinary alloc module code.
- The re-export means downstream code sees the same API as the actual `alloc` crate when this shim is substituted.

## Risks

- Any bootstrap misconfiguration could accidentally use or skip this shim, changing Miri's view of `alloc`.
- Because this file re-exports everything wholesale, it assumes the real `alloc` crate has already been built and is the authoritative implementation.
- The file itself gives no local tests or invariants beyond the bootstrap comment, so its correctness is mostly external to this source.

## Test/Build Signals

- Successful Miri/bootstrap builds that use `MIRI_REPLACE_LIBRS_IF_NOT_TEST` are the main signal.
- Ordinary `alloc` unit tests do not meaningfully exercise this shim unless the special Miri replacement path is active.
- A simple compile check verifies that `realalloc` is available and that `pub use realalloc::*` exposes the expected crate surface.
