# Research: sources/rust/library/std/src/panic.rs

## Purpose

`panic.rs` is the public `std::panic` facade. It defines hook-facing panic metadata, edition panic macro routing, unwind-safety exports and impls, panic entry helpers such as `panic_any`, `catch_unwind`, `resume_unwind`, process-wide abort configuration, and default panic backtrace configuration.

## Important APIs/Data Structures

- `PanicHookInfo<'a>` carries the hook payload, source `Location`, `can_unwind`, and `force_no_backtrace` flags.
- Deprecated `PanicInfo<'a>` aliases `PanicHookInfo<'a>` to avoid confusion with `core::panic::PanicInfo`.
- `panic_2015` is the legacy edition macro that routes empty, single-argument, display, and formatted panics into `rt` panic entry points.
- Re-exports include `Location`, `panic_2021`, `AssertUnwindSafe`, `RefUnwindSafe`, `UnwindSafe`, `abort_unwind`, and the hook functions from `panicking.rs`.
- `panic_any`, `catch_unwind`, `resume_unwind`, and `always_abort` are the primary callable APIs.
- `BacktraceStyle` plus the atomic `SHOULD_CAPTURE` encode the default hook's backtrace mode as `Option<BacktraceStyle>`.

## Control Flow

`PanicHookInfo` is constructed internally with payload and location references, then hooks query it through `payload`, `payload_as_str`, `location`, `can_unwind`, and `force_no_backtrace`. Display formatting emits `panicked at <location>` and appends string payloads when available.

`panic_any` forwards arbitrary `Any + Send + 'static` payloads to `crate::panicking::begin_panic`. `catch_unwind` delegates to the unsafe runtime shim in `panicking.rs`, while `resume_unwind` forwards a boxed panic payload without rerunning the panic hook. `always_abort` sets the global panic-count flag that makes future panics abort before hook or unwind work.

Backtrace configuration is lazy. `set_backtrace_style` stores an explicit style only when the `backtrace` feature is enabled. `get_backtrace_style` first returns `None` when backtraces are unsupported, otherwise returns a cached style or initializes it from `RUST_BACKTRACE`, falling back to the platform backtrace default or `Off`.

## Dependencies

The module depends on `core::panic` for shared panic types and macros, `crate::panicking` for runtime implementation, `Any` for payload typing, synchronization primitives for unwind-safety impls, `collections::HashMap`, formatting, environment access, platform backtrace defaults, and atomics for process-wide backtrace state.

## Integration Points

The public `std::panic` API is a thin integration layer over `std::panicking`. Panic hooks receive `PanicHookInfo` from `panic_with_hook`. Edition preludes import the `std` panic macro through `prelude/v1.rs` and `prelude/mod.rs`, so macro routing here affects ordinary `panic!` resolution. `catch_unwind` and `resume_unwind` form the safe public boundary around the panic runtime's unwind payloads.

## Risks

Hook metadata is intentionally borrowed and valid only while the hook runs. `payload_as_str` only recognizes `&'static str` and `String`, so `panic_any` payloads may not display specific contents. Backtrace state is global and lazily initialized, so later `RUST_BACKTRACE` changes have no effect after the first read or explicit set. `catch_unwind` only catches unwinding panics, not aborting panics, and dropping an `Err` payload may itself panic. `always_abort` is irreversible for the process.

## Test/Build Signals

Useful signals include std documentation tests for panic hooks, `panic_any`, `catch_unwind`, and `resume_unwind`; builds with and without the `backtrace` feature; tests that `RUST_BACKTRACE` values map to `Off`, `Short`, and `Full`; panic-runtime configurations including aborting panic modes; and edition tests ensuring `panic_2015`, `panic_2021`, and prelude macro selection still resolve to the intended `std` behavior.
