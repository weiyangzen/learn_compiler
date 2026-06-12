# Research: sources/rust/library/core/src/panic.rs

## Purpose

This file is the public `core::panic` module. It reexports panic metadata and unwind-safety types, defines edition-specific hidden `panic!` and `unreachable!` macro implementations, exposes `abort_unwind`, defines the internal `PanicPayload` bridge trait, and provides helper macros for const panic/assert behavior.

It is the module-level public facade for panic support, while the lower-level lang-item entry points live in `core::panicking`.

## Important APIs/Data Structures

- Reexports: `Location`, `PanicInfo`, `PanicMessage`, `AssertUnwindSafe`, `RefUnwindSafe`, and `UnwindSafe`.
- `panic_2015` and `panic_2021` are hidden edition-specific macro implementations for `panic!`.
- `unreachable_2015` and `unreachable_2021` are hidden edition-specific macro implementations for `unreachable!`.
- `pub fn abort_unwind<F: FnOnce() -> R, R>(f: F) -> R` is an unstable nounwind wrapper that aborts if the closure unwinds under unwinding panic runtimes.
- `pub unsafe trait PanicPayload: Display` is an unstable internal trait used by `std` and panic runtimes to pass owned or borrowed panic payloads without depending on `Box` in `core`.
- `const_panic!` and `const_assert!` are hidden internal macros used to select const-eval panic messages versus richer runtime messages.

## Control Flow

The edition macros route syntax into `crate::panicking` entry points. Literal and zero-argument panics call `panicking::panic`; formatted panics call `panicking::panic_fmt` with `const_format_args!`; 2015 single-expression panics call `panic_str_2015` for lint behavior. The 2021 macro treats all token forms other than the empty and `"{}"` cases as format arguments.

The unreachable macros prepend or embed the fixed "internal error: entered unreachable code" text and then route into panic paths. The 2015 macro uses `unreachable_display` for single-expression lint behavior.

`abort_unwind` simply calls `f()` in source form, but the `#[rustc_nounwind]` attribute is the behavioral hook: if unwinding crosses the function boundary, the runtime/compiler abort path is engaged.

`const_panic!` defines an inline local `const fn do_panic` and uses `intrinsics::const_eval_select!` to choose between a simple const-time literal panic and a runtime formatted panic. `const_assert!` branches on the condition and invokes `const_panic!` only on failure.

## Dependencies

The module depends on submodules `location`, `panic_info`, and `unwind_safe`. It imports `crate::any::Any` for `PanicPayload`, uses formatting through `crate::fmt::Display` in the trait bound, and routes macro expansions through `crate::panicking`, `crate::panic`, `crate::const_format_args!`, `crate::format_args!`, and `crate::intrinsics::const_eval_select!`.

The file is tightly coupled to rustc internal attributes: diagnostic items, macro transparency, `allow_internal_unstable`, `rustc_nounwind`, `track_caller`, and const-eval support.

## Integration Points

The reexports define the public surface consumed by `std::panic`, no-std panic handlers, and user code that wants panic location/message metadata. The hidden macros are selected by compiler macro plumbing for different Rust editions.

`PanicPayload` integrates `std` with panic runtime crates such as `panic_unwind` while avoiding allocation types in `core`. The const panic helpers integrate core APIs with const evaluation by allowing simpler compile-time diagnostics and richer runtime diagnostics from the same source-level helper.

## Risks

Macro behavior is compatibility-sensitive. Differences between 2015 and 2021 panic parsing are intentional, and changes can affect linting, const panic support, temporary lifetimes, and formatted panic messages.

`PanicPayload` is unsafe and internal. Implementations must honor one-time ownership transfer through `take_box` and avoid using moved-out payloads through `get`; misuse can corrupt panic runtime behavior.

The `abort_unwind` source body looks like a normal call, so its important behavior is attribute-driven. Removing or weakening `#[rustc_nounwind]` would change the safety boundary.

## Test/Build Signals

Relevant signals include macro expansion tests for `panic!` and `unreachable!` across editions, const-eval panic tests, no-std panic-handler builds, and compiler tests for `abort_unwind`/nounwind behavior.

Stability and diagnostic attributes are build-critical. Breakage may present as rustc bootstrap errors, changed diagnostics, or mismatched panic messages rather than ordinary unit-test failures.
