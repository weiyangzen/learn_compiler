# Research: sources/rust/library/core/src/panicking.rs

## Purpose

This file implements core's low-level panic entry points and compiler lang items. It funnels ordinary, formatted, const-evaluated, nounwind, bounds-check, pointer-check, enum-construction, coroutine-resume, and assertion panics into `PanicInfo` and ultimately the user/runtime-provided `#[panic_handler]`.

The module explicitly separates `core` behavior from `std` panic payload behavior: core panics always carry `fmt::Arguments`, while `std` can convert those into `Any` payloads.

## Important APIs/Data Structures

- `pub const fn panic_fmt(fmt::Arguments<'_>) -> !` is the `#[lang = "panic_fmt"]` formatted panic entry point.
- `pub const fn panic_nounwind_fmt(fmt::Arguments<'_>, force_no_backtrace: bool) -> !` constructs non-unwinding panic info and is marked `#[rustc_nounwind]`.
- `pub const fn panic(expr: &'static str) -> !` is the `#[lang = "panic"]` simple string panic path.
- `panic_const!` generates many lang-item functions in `pub mod panic_const`, such as overflow, division-by-zero, shift, and coroutine/async-gen resume panics.
- `pub const fn panic_nounwind`, `pub fn panic_nounwind_nobacktrace`, `pub fn unreachable_display`, `pub const fn panic_str_2015`, and `pub const fn panic_display<T: Display>` are higher-level wrappers used by macros, lints, and compiler-generated code.
- Private lang items include `panic_bounds_check`, `panic_misaligned_pointer_dereference`, `panic_null_pointer_dereference`, `panic_invalid_enum_construction`, `panic_cannot_unwind`, and `panic_in_cleanup`.
- `pub const fn const_panic_fmt` is the const-eval panic replacement path.
- `pub enum AssertKind { Eq, Ne, Match }`, `assert_failed`, and `assert_matches_failed` format assertion failure diagnostics.

## Control Flow

The primary flow is `panic_fmt` -> construct `PanicInfo::new(&fmt, Location::caller(), true, false)` -> call the extern Rust `#[lang = "panic_impl"]` function supplied by a panic handler. If `panic = "immediate-abort"`, the function aborts directly before constructing `PanicInfo`.

`panic_nounwind_fmt` uses `const_eval_select!`: in const evaluation it delegates to normal `panic_fmt`; at runtime it constructs `PanicInfo` with `can_unwind = false` and the requested `force_no_backtrace`, then calls `panic_impl`. The nounwind attribute ensures that a handler trying to unwind out of this path triggers abort-like behavior.

The simple string panic path uses `fmt::Arguments::from_str` to reduce code size and preserve literal messages as allocation-free `Arguments::as_str()` payloads. Generated `panic_const` functions use the same pattern for compiler-produced assertions.

Bounds and invalid pointer/enum panic lang items check `panic = "immediate-abort"` first, then route to ordinary or nounwind formatted panic paths. `const_panic_fmt` only supports compile-time string-like `fmt::Arguments`; otherwise it reaches `unreachable_unchecked` because that branch is intended only for const-eval machinery.

Assertion helpers reduce generic code bloat by taking concrete debug trait objects in `assert_failed_inner`, selecting an operator string from `AssertKind`, and formatting a two-line left/right debug diagnostic with optional user message.

## Dependencies

The file depends on `crate::fmt`, `crate::intrinsics::const_eval_select`, and `crate::panic::{Location, PanicInfo}`. It also calls `super::intrinsics::abort`, `crate::hint::unreachable_unchecked`, and panic macros from within `core`.

It is tightly coupled to rustc through lang items, `#[rustc_do_not_const_check]`, `#[rustc_const_stable_indirect]`, `#[rustc_nounwind]`, `#[track_caller]`, panic strategy cfgs, and MIR/codegen-generated assertion hooks.

## Integration Points

This is the main integration layer between compiler-generated panic sites and the runtime-provided panic implementation. The compiler calls lang items here for array bounds, null/misaligned pointer checks, invalid enum construction, cannot-unwind situations, cleanup panics, const-eval panics, and MIR assertion messages.

`core::panic` macros route into these functions. `PanicInfo` construction integrates with no-std `#[panic_handler]` implementations. The `panic_const` message list must stay aligned with compiler-side messages noted in comments.

## Risks

Lang item signatures and names are high risk. Several functions are called directly by codegen and comments warn that they must not gain extra arguments such as synthesized track-caller parameters.

Panic strategy handling is subtle. `panic = "immediate-abort"` must abort before formatting or handler calls. Nounwind paths must not allow unwinding to escape silently.

Const panic handling is attribute- and intrinsic-driven; ordinary-looking changes can break const evaluation. The `const_panic_fmt` unreachable branch relies on const-eval replacing or constraining calls as intended.

Panic message strings are compatibility-sensitive and some must remain synchronized with compiler internals such as `UnwindTerminateReason::as_str`.

## Test/Build Signals

Important signals include compiler UI tests for panic messages, bounds checks, null/misaligned pointer checks, invalid enum construction, `panic = "abort"` and `panic = "immediate-abort"` builds, const-eval panic tests, and no-std panic-handler tests.

Assertion formatting is exercised through `assert_eq!`, `assert_ne!`, and `assert_matches!` tests. Bootstrap failures around lang items or const-stability attributes are strong signals that this file's compiler contract changed incorrectly.
