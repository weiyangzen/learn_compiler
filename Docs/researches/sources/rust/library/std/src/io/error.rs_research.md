# Research: sources/rust/library/std/src/io/error.rs

## Purpose

`error.rs` defines `std::io::Error`, the `io::Result<T>` alias, reexports `ErrorKind` and `RawOsError`, and centralizes construction, inspection, formatting, downcasting, and conversion behavior for I/O errors. It is the public error facade used by the `Read`, `Write`, `Seek`, and `BufRead` traits in `io/mod.rs` and by the concrete I/O implementations in the rest of this subset.

The file also selects the internal representation module: `repr_bitpacked` on 64-bit non-UEFI targets, and `repr_unpacked` otherwise. This keeps the public API stable while allowing target-specific memory-layout optimizations.

## Important APIs/Data Structures

- `pub type Result<T> = result::Result<T, Error>` is the canonical result type for `std::io`.
- `pub struct Error { repr: Repr }` stores all error state behind an internal representation.
- `ErrorData<C>` is the logical variant model: `Os(RawOsError)`, `Simple(ErrorKind)`, `SimpleMessage(&'static SimpleMessage)`, and `Custom(C)`.
- `SimpleMessage` stores an `ErrorKind` plus a static string for allocation-free constant errors.
- `const_error!` constructs allocation-free `Error` values usable in const contexts through `Error::from_static_message`.
- `Custom` stores a user-provided boxed `dyn error::Error + Send + Sync` plus the externally visible `ErrorKind`.
- Constructors include `Error::new`, `Error::other`, `Error::last_os_error`, `Error::from_raw_os_error`, `From<ErrorKind>`, `From<NulError>`, and `From<TryReserveError>`.
- Inspection APIs include `raw_os_error`, `get_ref`, `get_mut`, `into_inner`, `downcast`, `kind`, and crate-private `is_interrupted`.
- Formatting and trait integration are provided by `fmt::Debug`, `fmt::Display`, and `error::Error`.

## Control Flow

Construction routes choose the lightest available representation. `From<ErrorKind>` creates a simple kind without heap allocation. `Error::new` and `Error::other` allocate a `Custom` box. `from_raw_os_error` stores the raw OS code. `const_error!` builds a `SimpleMessage` and routes through `from_static_message`.

Inspection methods decode `repr.data()` or `repr.data_mut()` and pattern-match on `ErrorData`. OS-backed errors expose raw codes and map their kind through `sys::io::decode_error_kind`; custom and simple forms return the stored kind directly. `into_inner` consumes the representation and only returns a boxed payload for `Custom`.

`downcast` first checks the borrowed custom payload type with `is::<E>()`, then consumes the representation and downcasts the boxed error. Non-custom errors, or custom errors of another type, are returned intact as `Err(self)`.

`Display` delegates to OS error strings, the inner custom error, `ErrorKind` formatting, or the static message. `Debug` delegates to `Repr` debug formatting, which expands OS errors into code, decoded kind, and system message.

## Dependencies

This file depends on `core::io::ErrorKind` and `RawOsError`, `crate::sys::io` for errno, error-kind decoding, interruption checks, and OS error strings, and `crate::error`/`crate::fmt` for trait implementations. It depends on either `error/repr_bitpacked.rs` or `error/repr_unpacked.rs` for concrete storage.

Allocator-backed paths use `Box`, `alloc::ffi::NulError`, and `alloc::collections::TryReserveError`. Constant-error paths rely on the local `SimpleMessage` layout assumptions that are also consumed by the bitpacked representation.

## Integration Points

`io/mod.rs` imports `Error`, `ErrorKind`, and `Result` as public module exports and uses crate-private constants like `READ_EXACT_EOF`, `WRITE_ALL_EOF`, and `INVALID_UTF8` in default trait methods. `impls.rs` uses the same constants for slice and cursor implementations.

The representation modules are not visible outside `io::error`, but they define size, drop behavior, and access semantics for every public `Error` method. `sys::io` is the platform integration point for errno and OS error text.

## Risks

The public behavior relies on `Repr::data`, `data_mut`, and `into_data` preserving the logical `ErrorData` variants exactly. Any representation bug can corrupt downcasting, formatting, or drop behavior.

`const_error!` and `SimpleMessage` are sensitive to layout/alignment requirements imposed by `repr_bitpacked`. Changing `SimpleMessage` or `Custom` layout must account for the pointer-tagging assumptions in the representation layer.

`downcast` uses `unreachable_unchecked` after a prior type check. If the representation changes or `data()` and `into_data()` diverge, that could become unsound.

`Error::last_os_error` must be called immediately after the platform operation because other library calls can overwrite the thread/process error slot.

## Test/Build Signals

`error/tests.rs` exercises size limits, debug formatting, constant errors, OS-code packing, simple-kind packing, simple-message packing, custom payload packing, `get_ref`/`get_mut`/`into_inner`, and `downcast` success and failure paths.

Build-time selection of `repr_bitpacked` versus `repr_unpacked` is controlled by target cfgs. On 64-bit non-UEFI targets, additional static assertions in `repr_bitpacked.rs` are a strong build signal for representation invariants.
