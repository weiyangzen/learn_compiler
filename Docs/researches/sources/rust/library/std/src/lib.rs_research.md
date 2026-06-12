# Research: sources/rust/library/std/src/lib.rs

## Purpose
This file is the crate root for Rust's standard library. It defines crate-wide documentation, feature gates, lint policy, allocator/runtime requirements, prelude import, external crate wiring, public module exports, macro re-exports, primitive documentation inclusion, and keyword documentation inclusion.

## Important APIs and Data Structures
- Crate attributes configure stability, rustdoc metadata, `#![no_std]`, panic runtime needs, lint policy, allocator defaults, unstable feature gates, and removed-feature diagnostics.
- `pub mod prelude` plus `#[prelude_import] use prelude::rust_2024::*;` establishes the standard prelude used by dependent crates.
- External crates include `alloc` as `alloc_crate`, platform-dependent `libc`, `unwind`, optional `miniz_oxide`, and test-only `realstd`.
- Public re-exports expose core modules (`any`, `cell`, `cmp`, `future`, `iter`, `mem`, `ops`, etc.) and alloc modules (`borrow`, `boxed`, `fmt`, `string`, `vec`, etc.).
- Public modules include `thread`, `ascii`, `backtrace`, `collections`, `env`, `error`, `ffi`, `fs`, `hash`, `io`, `net`, `os`, `panic`, `path`, `process`, `sync`, and `time`.
- Special modules expose `simd`, `autodiff`, `task`, and `arch`.
- Macro exports are pulled from `core` and the local `macros` module.

## Control Flow
There is no ordinary runtime control flow. Compilation proceeds through crate attributes, feature enablement, prelude declaration, extern crate declarations, local macro loading, runtime module loading, and then public re-export/module declarations. The file also includes `primitive_docs.rs` and `keyword_docs.rs` so rustdoc can render crate-root primitive and keyword pages.

## Dependencies
The crate root depends on `core`, `alloc`, `unwind`, platform `sys` modules, `std_detect`, portable SIMD sources, backtrace sources, and optional platform crates such as `libc` and `miniz_oxide`. Test builds depend on `test` and import the real `std` as `realstd` to avoid duplicate lang item/global conflicts.

## Integration Points
This file is the central integration point for the whole standard library. It defines what downstream crates see as `std`, what rustdoc renders, which unstable compiler/library features `std` may use internally, which modules are stable or unstable, and how macros from `core`, `alloc`, and local `std` implementations become available at the crate root.

## Risks
- Re-export or module-order changes can break public API, rustdoc, prelude behavior, or compiler assumptions.
- Feature-gate lists are tightly coupled to compiler internals and staged API policy.
- Test-mode `realstd` handling prevents duplicate lang items; accidental changes can break the standard library test harness.
- Included docs and external path modules must remain aligned with repository layout.
- Platform conditionals for `libc`, `miniz_oxide`, architecture detection, and `sys` are broad and can regress target-specific builds.

## Test/Build Signals
Signals include successful `std` compilation for supported targets, rustdoc builds, doctests, tidy checks, standard library test builds, target-specific bootstrap builds, and compiler tests that rely on `std` crate-root macros, modules, and re-exports.
