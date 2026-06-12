# Research: sources/rust/library/alloc/src/lib.rs

## Purpose

This is the crate root for Rust's core allocation and collections library. It sets the crate-wide documentation, feature gates, lints, `no_std` allocator requirement, internal macro inclusion, and public module layout for smart pointers, strings, slices, vectors, collections, and allocation APIs.

The crate targets `no_std` users and the standard library implementation: its contents are normally re-exported through `std`, but can also be used directly by crates that depend on `alloc`.

## Important APIs/Data Structures

- Crate attributes define stability, rustdoc behavior, `#![no_std]`, `#![needs_allocator]`, and strict unsafe/lint policy such as `deny(unsafe_op_in_unsafe_fn)` and `deny(fuzzy_provenance_casts)`.
- Feature gates enable allocator APIs, raw pointer internals, formatting internals, const heap work, unsizing/coercion, trusted iterator traits, staged API, and other internal compiler/library features.
- Internal modules: `macros` and `raw_vec`.
- Public modules: `alloc`, `borrow`, `boxed`, `bstr`, `collections`, `ffi`, `fmt`, `intrinsics`, `rc`, `slice`, `str`, `string`, `sync`, `task`, `vec`, and `wtf8`, with several cfg gates.
- Hidden `__export` re-exports `core::format_args` and `core::hint::must_use` for macro expansions.

## Control Flow

This file has compile-time control flow through attributes and `cfg` gates. It includes `macros` before other modules so internal macros are available, then declares the raw allocation helper module, then exposes public modules based on feature and target configuration.

There is no runtime function body here; the file is a module graph and crate-configuration entry point.

## Dependencies

- Depends on `core` as the no-std base.
- Requires an allocator through `#![needs_allocator]`.
- Depends on compiler feature gates and staged API attributes for standard-library development.
- Directly includes listed sibling files `macros.rs`, `raw_vec/mod.rs`, `fmt.rs`, `intrinsics.rs`, and `rc.rs`.

## Integration Points

- `std` re-exports this crate's contents for ordinary users.
- The public modules provide foundational types used throughout Rust programs: `Box`, `Rc`, `Arc`, `Vec`, `String`, collections, allocation traits, and formatting.
- `__export` exists specifically so exported macros can refer to compiler/core helpers through `$crate` without exposing them as normal stable APIs.
- Conditional modules shape platform and build profiles: `rc` is omitted under `no_rc`, `sync` requires pointer atomics and no `no_sync`, and heap-allocating modules respect `no_global_oom_handling`.

## Risks

- Feature-gate drift can break library compilation or expose APIs under the wrong stability state.
- Module ordering matters for macros; moving `mod macros` later can break downstream modules.
- Cfg combinations are a major risk surface. `no_rc`, `no_sync`, `no_global_oom_handling`, test builds, and target atomics all change the visible crate API.
- Strict unsafe and provenance lints mean implementation modules must keep unsafe operations explicit and pointer provenance-aware.

## Test/Build Signals

- A successful build of `alloc` under normal, test, Miri, and constrained cfg combinations is the primary signal.
- Rustdoc should render crate-level docs, auto-cfg annotations, and intra-doc links without warnings promoted by the configured doc lints.
- Public module availability should match cfg expectations, especially `rc`, `sync`, `ffi`, `task`, and heap-dependent APIs.
