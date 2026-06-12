# Research: sources/rust/src/bootstrap/src/utils/tracing.rs

## Purpose

This module provides bootstrap tracing wrappers that compile away when the `tracing` Cargo feature is disabled and a feature-gated tracing backend that prints structured logs and writes Chrome trace JSON.

## Important APIs and Data Structures

Exported macros are `trace!`, `debug!`, `warn!`, `info!`, `error!`, and `trace_io!`. Feature-gated APIs include `IO_SPAN_TARGET`, `format_location`, `trace_cmd`, and `setup_tracing`. The inner implementation defines `TracingGuard`, `FieldValues`, `TracingPrinter`, span extensions for step/command names, and a custom `Layer` implementation.

## Control Flow

Without the feature, log-level macros expand to no tracing calls. With the feature, `setup_tracing` installs a registry with an `EnvFilter`, a stderr printer, and a `tracing_chrome` layer that writes to a temporary file. Span creation records fields, special-cases bootstrap step, command, and I/O targets, indents nested spans on enter/exit, and `TracingGuard::copy_to_dir` moves the trace JSON into the requested output directory.

## Dependencies

It depends on `tracing`, `tracing_subscriber`, `tracing_chrome`, `chrono`, `tempfile`, bootstrap `STEP_SPAN_TARGET`, `BootstrapCommand` fingerprints, and helper `move_file`. Its public macros are exported at crate level and therefore affect tracing call sites throughout bootstrap.

## Integration Points

Bootstrap command execution, step execution, I/O helpers, and diagnostic setup integrate through these wrappers. The Chrome trace output is useful for performance investigation, while the stderr printer makes nested bootstrap activity readable in CI logs or local runs.

## Risks

Direct use of upstream tracing macros outside the wrappers can break non-tracing builds. Field-name assumptions such as `step_name`, `cmd_name`, and `location` are coupled to span call sites. Global subscriber setup can only happen once, and panics in formatting or span extension lookups would affect tracing-enabled bootstrap runs.

## Test and Build Signals

Build signals include successful bootstrap compilation with and without `feature = "tracing"`. Runtime signals include readable nested stderr spans, correct command/step names in Chrome traces, a moved `chrome-trace.json`, and no tracing setup failure when early config parsing emits events.
