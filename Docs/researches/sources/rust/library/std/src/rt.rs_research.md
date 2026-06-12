# Research: sources/rust/library/std/src/rt.rs

## Purpose

`rt.rs` contains hidden, unstable Rust runtime services used around program startup, panic handling, cleanup, and the `#[lang = "start"]` entry point. It is not intended as a stable public runtime API.

## Important APIs and Data Structures

- Re-exports panic entry points such as `begin_panic`, `panic_count`, `panic_display`, and `panic_fmt`.
- Runtime macros `rtprintpanic`, `rtabort`, `rtassert`, and `rtunwrap` print fatal runtime diagnostics and abort.
- `init`, `thread_cleanup`, `cleanup`, `lang_start_internal`, and `lang_start` orchestrate one-time runtime lifecycle.
- `__rust_abort` provides the panic runtime with an internal abort symbol in non-test builds.

## Control Flow

`lang_start` wraps user `main`, runs it through short backtrace setup, converts the return via `Termination::report`, and delegates to `lang_start_internal`. Startup calls `init` once, which records the main thread id and invokes `sys::init`. User `main` is caught with `panic::catch_unwind`; a panic payload is dropped carefully, and panicking programs return code `101`. Cleanup flushes I/O and calls `sys::cleanup` once, then `unique_thread_exit` guards C `exit` interactions.

## Dependencies

The file depends on panicking internals, `thread::main_thread`, `Once`, `sys::{init, cleanup, exit}`, `io::cleanup`, backtrace startup, and `process::abort`. It also uses `Any` payloads and `mem::forget` to avoid double panic payload drops.

## Integration Points

Compiler-generated startup calls the `#[lang = "start"]` function. The process module's `Termination` trait feeds exit-code conversion into runtime startup. Panic runtimes depend on `__rust_abort`, and platform code provides `sys::init`, `sys::cleanup`, and panic-output support.

## Risks

Unwinding out of runtime startup or cleanup is treated as fatal because it can cross Rust-controlled boundaries unsafely. Cleanup is not guaranteed on abort or foreign entry. `sigpipe` configuration is compiler-driven and platform-sensitive. Changes here can affect every std binary's startup, panic exit code, I/O flushing, and C `exit` safety.

## Test and Build Signals

Signals include non-test builds that link `lang_start`, panic runtime linkage for `__rust_abort`, startup tests for `main` return values, panic exit-code behavior, and target builds covering `sys::init`/`cleanup` paths. Runtime regressions are often seen as link failures, double-panics during startup/cleanup, unflushed output, or wrong panic exit status.
