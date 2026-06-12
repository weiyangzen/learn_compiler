# Research: sources/rust/library/core/src/panic/panic_info.rs

## Purpose

This file defines `core::panic::PanicInfo<'a>` and `PanicMessage<'a>`, the metadata passed to a `#[panic_handler]` in `core`/no-std contexts. It packages a formatted panic message, source `Location`, unwind permission, and backtrace suppression flag.

It separates core panic metadata from `std::panic::PanicHookInfo`, which can carry arbitrary payloads.

## Important APIs/Data Structures

- `pub struct PanicInfo<'a>` is marked `#[lang = "panic_info"]` and stores `message: &fmt::Arguments<'a>`, `location: &Location<'a>`, `can_unwind: bool`, and `force_no_backtrace: bool`.
- `pub struct PanicMessage<'a>` wraps `&fmt::Arguments<'a>` for formatting and literal-message inspection.
- `pub(crate) fn PanicInfo::new(...)` constructs panic info for `core::panicking`.
- `pub fn message(&self) -> PanicMessage<'_>` exposes the formatted panic message wrapper.
- `pub fn location(&self) -> Option<&Location<'_>>` currently always returns `Some`.
- Deprecated `pub fn payload(&self) -> &(dyn Any + Send)` returns a dummy payload for compatibility only.
- Unstable `pub fn can_unwind(&self) -> bool` reports whether a panic handler may unwind.
- Internal unstable `pub fn force_no_backtrace(&self) -> bool` reports backtrace suppression.
- `PanicMessage::as_str()` returns `Option<&'static str>` when the formatted arguments are known to be a static string.

## Control Flow

`PanicInfo::new` directly stores its four fields. Accessors are simple field reads or wrappers. `location()` wraps `self.location` in `Some`, with a note that if this ever changes, `std::panicking::default_hook` and `core::panicking::panic_fmt` need updates.

The deprecated `payload()` constructs a local zero-sized `NoPayload` value and returns it as `&(dyn Any + Send)`. This is intentionally not useful for core panic payload inspection.

Formatting control flow is direct: `Display for PanicInfo` writes "panicked at ", formats the location, writes a separator, and then writes the stored `fmt::Arguments`. `Display` and `Debug` for `PanicMessage` both delegate to `write_fmt`.

## Dependencies

The file depends on `crate::fmt::{self, Display}`, `crate::panic::Location`, and `crate::any::Any` for the compatibility payload method. It is constructed by `core::panicking` and reexported by `core::panic`.

`PanicMessage::as_str` depends on `fmt::Arguments::as_str` and carries const-stability tied to that formatting API.

## Integration Points

`PanicInfo` is the argument type for the `#[panic_handler]` lang item. `core::panicking::panic_fmt` and `panic_nounwind_fmt` create it and pass it to the handler. No-std runtimes inspect it to print diagnostics, abort, or unwind according to platform policy.

The type intentionally aligns partially with `std::panic::PanicHookInfo` for source compatibility, but differs in payload semantics. The `can_unwind` and `force_no_backtrace` fields integrate with panic runtime decisions about aborting and diagnostics.

## Risks

`payload()` is deprecated because it never returns useful core payload data. Code that assumes it matches `std::panic::PanicHookInfo::payload` will be wrong.

`location()` currently always returns `Some`; downstream hooks may rely on that even though the return type allows `None`. Changing that behavior requires coordinated default-hook and panic formatting changes.

The lifetime of `fmt::Arguments` and location references is tightly bound to panic construction. Panic handlers must not store borrowed references beyond their validity assumptions.

## Test/Build Signals

Signals include no-std panic-handler compile tests, panic display output tests, `PanicMessage::as_str` tests for literal panics, deprecation checks for `payload`, and unstable-feature tests for `can_unwind`.

The lang item and stability attributes are build-critical. Changes here often surface as compiler or core bootstrap failures rather than isolated unit-test failures.
