# Research: sources/rust/src/tools/miri/src/bin/log/tracing_chrome.rs

## Purpose

This feature-gated module is a vendored and modified Chrome trace layer compatible with rustc's private `tracing` stack. It writes tracing spans and events to Chrome/Perfetto JSON trace files for Miri profiling.

## Important APIs/Data Structures

- `ChromeLayer<S>` implements a tracing-subscriber layer that sends trace messages to a writer thread.
- `ChromeLayerBuilder<S>` configures output writer/file, argument inclusion, location inclusion, trace style, and name/category functions.
- `TraceStyle` supports `Threaded` and `Async` trace layouts, with Miri's custom `tracing_separate_thread` span field behavior.
- `FlushGuard` flushes, starts a new trace, or stops and joins the writer thread on drop.
- `ThreadData`, `Callsite`, `Message`, and `EventOrSpan` carry event data across tracing callbacks and the writer thread.

## Control Flow

Builder construction creates a layer plus `FlushGuard`. The layer records span enter/exit and events, formats metadata/args into JSON objects, sends messages over an mpsc channel, and a background thread writes a JSON array to a file or custom writer. Dropping `FlushGuard` sends a stop message and joins the writer thread.

## Dependencies

The module is compiled only with `feature = "tracing"`. It depends on rustc-private `tracing_core` and `tracing_subscriber` through `rustc_log`, plus `serde_json`, standard mpsc channels, mutexes, atomics, thread locals, and file I/O.

## Integration Points

`setup.rs` builds this layer when `MIRI_TRACING` is set and registers it with rustc's logger. `rustfmt.toml` intentionally ignores this file because it is copied from `tracing-chrome` with local modifications.

## Risks

This is vendored compatibility code, so upstream `tracing-chrome` fixes do not arrive automatically. The writer thread must be stopped via `FlushGuard` or output JSON can be unterminated. Compatibility with Perfetto depends on Miri-specific modifications such as signed IDs and elapsed-time handling.

## Test/Build Signals

Signals are successful feature-enabled compilation, running Miri with `MIRI_TRACING=1`, opening the generated `trace-*.json` in Perfetto, and verifying trace files are complete after normal exit.
