# Research: sources/rust/library/stdarch/crates/core_arch/src/lib.rs

## Purpose

This file is the crate root for `core_arch`. It configures crate-wide documentation, lint policy, feature gates, `no_std` behavior, and the public `arch` facade that re-exports architecture-specific intrinsics.

The root is intentionally small. Most architecture implementation lives behind `#[path = "mod.rs"] mod core_arch;`; this file establishes the compilation environment and stable public export boundary.

## Important APIs/Data Structures

- `#![doc = include_str!("core_arch_docs.md")]` injects crate-level documentation from a sibling markdown file.
- `#![no_std]` makes the crate depend on `core` rather than `std` in normal builds.
- `#[cfg(test)] #[macro_use] extern crate std;` restores `std` only for tests.
- `mod core_arch;` loads the architecture implementation module from `src/mod.rs`.
- `pub mod arch` is the key public API. It re-exports `crate::core_arch::arch::*` and `core::arch::asm`.
- The root imports a broad set of `core` modules (`array`, `cmp`, `ffi`, `intrinsics`, `mem`, `ptr`, and others) for use by submodules through crate scope.

There are no local data structures in this file; its main API role is crate configuration and re-export.

## Control Flow

Compilation proceeds through crate attributes first:

1. Documentation, lint allowances, lint denials, and feature gates are declared.
2. Test-only features and imports are enabled under `cfg(test)`.
3. The crate is marked `no_std` and stable as `stdsimd` since Rust `1.27.0`.
4. `core_arch` is loaded from `mod.rs`.
5. The public `arch` module re-exports implementation-specific architecture APIs plus inline assembly.

There is no runtime control flow. Behavior is controlled entirely by compiler configuration, conditional compilation, and module re-exporting.

## Dependencies

- Depends on `core` for normal operation and exports `core::arch::asm`.
- Depends on `std` only during tests.
- Depends on `core_arch_docs.md` for crate-level docs.
- Depends on `src/mod.rs` as the implementation entry point for architecture modules.
- Requires many nightly/internal features, including SIMD FFI, LLVM intrinsic linking, target-feature gates for several architectures, staged API support, inline assembly architecture support, and unstable architecture-specific features.
- Test builds require additional feature gates such as `test`, `abi_vectorcall`, and `stdarch_internal`.

## Integration Points

- This file is the public integration boundary consumed by users through `core_arch::arch`.
- `pub use crate::core_arch::arch::*` connects every architecture-specific module to the crate-level public namespace.
- `pub use core::arch::asm` keeps inline assembly available beside architecture intrinsics.
- The `#[stable(feature = "stdsimd", since = "1.27.0")]` annotations mark the crate and `arch` facade as part of the stable standard SIMD surface, even while many individual intrinsics may remain unstable in submodules.
- Crate-level lint and feature settings directly affect all architecture files, including Hexagon HVX modules that depend on `link_llvm_intrinsics`, `repr_simd`, `simd_ffi`, `abi_unadjusted`, and target-feature attributes.

## Risks

- The file enables a large set of internal and nightly features. Removing or renaming any feature gate can break architecture modules far from this root.
- `#![deny(rust_2018_idioms)]` and `#![deny(clippy::missing_inline_in_public_items)]` impose crate-wide standards; new public APIs in submodules must stay inline-annotated.
- `#![allow(unsafe_op_in_unsafe_fn)]` reflects the intrinsic-heavy style but can hide missing explicit unsafe blocks if policy changes.
- The stable public `arch` facade means changes to re-export behavior can alter user-facing API availability.
- The `no_std` root means accidental `std` dependencies outside `cfg(test)` would break normal builds.

## Test/Build Signals

- Doc tests are configured to deny warnings while allowing some common dead-code and unused-variable patterns.
- Test builds enable `std`, `stdarch_internal`, architecture feature detection gates for selected targets, and extra ABI support.
- Clippy signal is strict for public inline annotations and lenient for intrinsic-style code patterns such as many arguments, casts, short variable names, and missing safety docs.
- A basic build signal for this file is that crate attributes parse on the active compiler and all named feature gates are recognized.
- A useful integration signal is that `pub mod arch` successfully re-exports `core_arch::arch::*` and `core::arch::asm` without introducing `std` into normal builds.
