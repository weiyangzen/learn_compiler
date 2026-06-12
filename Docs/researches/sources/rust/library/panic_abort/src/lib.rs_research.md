# Research: sources/rust/library/panic_abort/src/lib.rs

## Purpose

`lib.rs` is the aborting panic runtime implementation. It exposes compiler-known panic runtime symbols that discard cleanup/unwind behavior and terminate through the platform abort path.

## Important APIs and Data Structures

- Crate attributes mark this as `no_std`, unstable, and `#[panic_runtime]`.
- `__rust_panic_cleanup` is an internal symbol that is unreachable for aborting panics.
- `__rust_start_panic` is the runtime entry point called with a `PanicPayload`.
- Conditional modules `android` and `zkvm` attach abort messages on those targets.
- The `personalities` module defines Emscripten `rust_eh_catch_typeinfo` compatibility data when needed.

## Control Flow

`__rust_start_panic` optionally forwards the panic payload to platform-specific message hooks, declares the `std::rt` internal `__rust_abort` symbol, and calls it. The function never returns. `__rust_panic_cleanup` is present for ABI completeness but calls `unreachable!()`.

## Dependencies

The file depends on `core::any::Any`, `core::panic::PanicPayload`, compiler internal attributes, and the `std::rt` abort symbol supplied outside this crate. Android and zkVM builds depend on their sibling modules.

## Integration Points

The compiler links this crate as the panic runtime for aborting builds. The exported internal symbols match the runtime ABI expected by `std`, `core`, and panic lowering. The personality-related compatibility symbol exists to satisfy linking expectations even though no unwinding runtime is active.

## Risks

The internal symbol names and signatures are ABI-sensitive. Accidentally doing work after `__rust_abort` or allowing cleanup to run would violate abort semantics. The compatibility personality comments describe subtle interactions between shipped `core`/`std` artifacts compiled with unwind settings and the selected panic runtime.

## Test and Build Signals

Build success as a panic runtime is the primary signal. Abort-mode tests should terminate rather than unwind, and Android/zkVM builds should include the message shims. Emscripten abort builds should link the catch typeinfo compatibility symbol when required.
