# Research: sources/rust/library/core/src/ffi/mod.rs

## Purpose

This file is the public `core::ffi` module facade. It gathers C-compatible primitive aliases, borrowed C string support, C variadic support, and the `c_void` representation used for opaque C pointers.

## Important APIs and Data Structures

- Re-exports `CStr`, `FromBytesUntilNulError`, and `FromBytesWithNulError` from `c_str`.
- Declares `pub mod c_str`, private `va_list`, and private `primitives`.
- Re-exports stable C primitive aliases such as `c_char`, `c_int`, `c_long`, `c_float`, and `c_double`.
- Re-exports unstable size-related aliases `c_size_t`, `c_ptrdiff_t`, and `c_ssize_t`.
- Re-exports unstable C variadic types `VaList` and `VaArgSafe`.
- Defines `#[lang = "c_void"] pub enum c_void` with two hidden private variants and `repr(u8)`.

## Control Flow

The module has little runtime control flow. It establishes module structure and visibility, then defines `c_void` and its `Debug` implementation. At the bottom, a target-specific empty `unsafe extern "C"` block with `#[link]` attributes requests the MSVC C runtime default library on Windows MSVC targets, choosing `msvcrt` or `libcmt` according to `crt-static`.

## Dependencies

It depends directly on local sibling modules `c_str`, `va_list`, and `primitives`, plus `crate::fmt` for `c_void` debugging. The Windows MSVC link block depends on target configuration attributes.

## Integration Points

This module is the stable import path for `core::ffi::*` and therefore also influences `std::ffi` and `std::os::raw` style usage. The `c_void` lang item is compiler-recognized and intentionally shaped so LLVM sees C void pointers as `i8*`-compatible while Rust code cannot construct meaningful values of the hidden enum variants. The `va_list` re-export is feature-gated under `c_variadic`.

## Risks

Changing re-export names or stability attributes can break public API compatibility. `c_void` layout is subtle: the hidden variants keep the enum inhabited and avoid misuse while preserving backend expectations. The MSVC link attributes are target-sensitive and can affect linking behavior even though there is no Rust code body.

## Test and Build Signals

Build signals are mainly target configuration checks and stability gates. `c_void` has a simple `Debug` implementation that can be covered by formatting tests. Link behavior is validated by target builds, especially Windows MSVC with and without `crt-static`.
