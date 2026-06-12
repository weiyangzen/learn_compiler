# Research: sources/rust/compiler/rustc_driver_impl/src/signal_handler.rs

## Purpose

`signal_handler.rs` installs Unix signal handlers that print a backtrace when rustc is interrupted by serious signals such as SIGILL, SIGBUS, or SIGSEGV, primarily to diagnose stack overflows and crashes.

## Important APIs/Data Structures

`KILL_SIGNALS` lists handled signals. `print_stack_trace` is the unsafe signal handler. `RawStderr` provides direct stderr writes. `raw_errln!` writes best-effort messages. Public module API is `pub(super) fn install()`. `min_sigstack_size` computes the alternate signal stack size.

## Control Flow

`install` allocates an alternate signal stack, registers `print_stack_trace` with `sigaction`, and enables `SA_NODEFER`, `SA_RESETHAND`, and `SA_ONSTACK`. On signal, the handler collects raw backtrace frames into a static buffer, prints symbolized frames, detects repeated cycles to compress recursive stack overflows, emits notes and a suggested `RUST_MIN_STACK` increase for SIGSEGV, then returns so the reset signal behavior can continue.

## Dependencies

The file depends on `libc`, raw allocation APIs, `rustc_interface::util::{DEFAULT_STACK_SIZE, STACK_SIZE}`, and low-level formatting to unbuffered stderr. It is compiled only on supported Unix targets through `cfg` in `lib.rs`.

## Integration Points

`rustc_driver_impl::main` calls `signal_handler::install` during process startup. The `Cargo.toml` `libc` target dependency must stay in sync with the `cfg` gates.

## Risks

Signal handlers are highly constrained; this code uses unsafe global buffers, raw writes, C backtrace functions, and an allocated alternate stack. Reentrancy is explicitly unsafe. Platform ABI differences and async-signal-safety limitations are the main hazards.

## Test/Build Signals

Build signals include supported Unix builds and absence of `libc` dependency drift. Runtime validation would involve controlled crash/stack-overflow tests checking that a backtrace and stack-size hint are printed without deadlock.
