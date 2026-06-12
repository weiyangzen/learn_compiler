# Research: sources/rust/library/core/src/lib.rs

## Purpose

`lib.rs` is the crate root for Rust's dependency-free `core` library. It defines crate-level documentation, lint and feature gates, compiler integration attributes, the core prelude import, macro wiring, public module layout, primitive numeric re-exports, architecture modules, portable SIMD plumbing, and primitive documentation inclusion.

## Important APIs and Data Structures

- Crate attributes establish `core` as `#![no_core]`, stable since `1.6.0`, with staged API, lang-item, intrinsic, const, target-feature, and internal compiler features enabled.
- `extern crate self as core` allows `core::` paths inside intra-doc links and crate code.
- `pub mod prelude` plus `#[prelude_import] use prelude::rust_2024::*;` installs the core prelude.
- `mod macros` and `mod internal_macros` provide exported macros and internal helper macros; `assert_matches`, `debug_assert_matches`, `derive`, and `cfg_select` are explicitly re-exported.
- Public module declarations expose foundational modules such as `hint`, `intrinsics`, `mem`, `ptr`, `borrow`, `clone`, `cmp`, `convert`, `default`, `error`, `marker`, `ops`, `array`, `cell`, `char`, `ffi`, `iter`, `option`, `panic`, `pin`, `range`, `result`, `sync`, `fmt`, `hash`, `slice`, `str`, `future`, and `task`.
- Numeric primitive modules are wired through `legacy_int_modules` and explicit `f16`, `f32`, `f64`, and `f128` paths.
- `core_arch`, `arch`, `core_simd`, and `simd` integrate architecture-specific and portable SIMD code.
- `include!("primitive_docs.rs")` attaches primitive type documentation at the crate root.

## Control Flow

This file executes no runtime logic; its control flow is crate construction. The compiler reads crate attributes first, loads the prelude before the prelude import, makes macro definitions available early, then declares public and private modules in dependency-sensitive order. Architecture and SIMD modules are pulled in with explicit `#[path]` attributes from sibling repositories inside the Rust source tree.

## Dependencies

The crate root depends on compiler support for `no_core`, lang items, intrinsics, staged API attributes, many unstable feature gates, and target-specific features. It also depends on sibling source modules under `library/core/src`, plus external source-tree paths under `stdarch` and `portable-simd`. Documentation depends on included markdown and generated primitive docs.

The documented platform assumptions include memory routines such as `memcpy`, `memmove`, `memset`, `memcmp`, `bcmp`, and `strlen`, a panic handler, and `rust_eh_personality` when unwinding support is needed.

## Integration Points

`lib.rs` is the top-level integration point for the Rust compiler and every crate that depends on `core`, including `std`, `alloc`, `no_std` crates, Miri, rustdoc, and target-specific architecture crates. Public modules declared here define the stable import surface for `core::*`; feature-gated modules coordinate with compiler feature tracking and rustdoc stability presentation.

## Risks

Module ordering and macro availability are fragile because the prelude and macros must be defined before use. Feature gate changes can accidentally expose unstable APIs or break internal compiler builds. `no_core` and lang-item integration means missing or renamed modules can cause compiler bootstrap failures. The external `stdarch` and `portable-simd` path inclusions must keep working even though those subtrees are maintained separately.

## Test and Build Signals

Signals include a full `core` build across supported targets, rustdoc generation with correct stability and auto-cfg rendering, bootstrap compiler tests, `no_std` smoke tests, target architecture tests, portable SIMD feature-gated tests, doctests where enabled, and validation that primitive docs and prelude imports resolve correctly.
