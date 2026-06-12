# Research: sources/rust/library/panic_unwind/src/lib.rs

## Purpose

`lib.rs` is the public panic runtime glue for unwind-backed Rust panics. It selects a platform backend and exports the compiler/runtime symbols used to start panics and clean up caught panic payloads.

## Important APIs and Data Structures

- Crate attributes mark this as `no_std`, unstable, and `#[panic_runtime]`, with internal feature gates for panic/unwind integration.
- `cfg_select!` maps target cfgs to backend modules: `emcc`, `hermit`, `dummy`, `gcc`, `miri`, or `seh`.
- `__rust_panic_cleanup(payload: *mut u8)` returns a boxed Rust panic payload as a raw trait object pointer.
- `__rust_start_panic(payload: &mut dyn PanicPayload)` takes ownership of the payload box and delegates to the backend.
- External symbols `__rust_drop_panic` and `__rust_foreign_exception` are std handlers for invalid panic drops and foreign exceptions.

## Control Flow

At compile time, `cfg_select!` chooses one backend as `imp`. At runtime, `__rust_start_panic` takes the boxed payload out of `PanicPayload`, passes it to `imp::panic`, and returns the backend unwind error code only if raising the exception failed. When a panic is caught, `__rust_panic_cleanup` delegates to `imp::cleanup` and leaks the returned box back to the caller as a raw pointer.

## Dependencies

The file depends on `alloc::boxed::Box`, `core::any::Any`, `core::panic::PanicPayload`, compiler internal panic runtime attributes, and one platform-specific backend module.

## Integration Points

The compiler and standard library link this crate for unwind-mode panic handling. The exported internal symbols form the ABI between compiler-generated panic code, `std::panic::catch_unwind`, and backend-specific unwinder mechanisms.

## Risks

Target selection is high risk: a wrong cfg branch can select an aborting dummy backend, an unsupported unwinder, or the wrong ABI. The raw pointer/box ownership transfer in both exported functions must remain exact to avoid leaks, double frees, or invalid trait object recovery.

## Test and Build Signals

Cross-target builds should exercise each cfg branch. Runtime signals include ordinary unwinding, successful `catch_unwind` payload recovery, correct handling of unhandled panics, and foreign-exception paths invoking std's foreign exception handler.
