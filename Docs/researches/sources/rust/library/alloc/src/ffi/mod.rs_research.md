# Research: sources/rust/library/alloc/src/ffi/mod.rs

## Purpose

This file is the allocation-backed FFI module entry point. It documents Rust/C string representation differences and exposes owned C-string utilities from the `c_str` submodule.

## Important APIs/Data Structures

- Re-exports `CString` as the owned, allocation-backed C-compatible string type.
- Re-exports `FromVecWithNulError`, `IntoStringError`, and `NulError`.
- Declares public module `c_str`, stabilized under `c_str_module`.
- Documentation explains how `CString` and borrowed `core::ffi::CStr` bridge Rust strings and C ABI strings.

## Control Flow

There is no runtime control flow in this file beyond module export resolution. Its functional role is compile-time organization: expose selected `c_str` items at `alloc::ffi` and make the `c_str` module public.

## Dependencies

The file depends on the sibling `c_str` module and documentation links to `String`, `str`, `char`, and `core::ffi::CStr`. Stability attributes gate the module and re-exports.

## Integration Points

Users of `alloc::ffi` and `std::ffi` reach `CString` and its errors through these re-exports. The module-level docs establish the intended integration pattern with foreign code: use `CString` for Rust-owned buffers passed to C and `CStr` for borrowed C-owned strings.

## Risks

The main risk is documentation/API surface drift. If `c_str.rs` adds, removes, or changes public types, this module must keep re-exports and docs aligned. The docs must remain clear about nul terminators, interior nuls, UTF-8 assumptions, pointer lifetime, and ownership so callers do not misuse FFI APIs.

## Test/Build Signals

Build signals are successful compilation of the public re-exports and rustdoc link checking for the module documentation. Doctests in `c_str.rs` provide the behavioral validation for the exported types; this file itself is primarily an API/documentation surface.
