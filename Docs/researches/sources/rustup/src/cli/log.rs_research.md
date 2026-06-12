# Research: sources/rustup/src/cli/log.rs

## Purpose

`log.rs` builds rustup's tracing subscriber stack and formats user-facing log events. It supports classic rustup-style stderr messages by default, explicit `RUSTUP_LOG` directives, and optional OpenTelemetry tracing.

## Important APIs and Data Structures

- `tracing_subscriber(process)` returns a subscriber and a reload handle for the console `EnvFilter`.
- `console_logger()` creates the stderr formatting layer.
- `EventFormatter` formats tracing events as `level: message`.
- `NotificationLevel::fg_color()` maps trace/debug/warn/error levels to colors.
- With the `otel` feature, `telemetry()`, `telemetry_default_tracer()`, `GlobalTelemetryGuard`, and `set_global_telemetry()` configure OTLP tracing.

## Control Flow

Startup code calls `tracing_subscriber()` and installs the returned subscriber globally. If `RUSTUP_LOG` is set, the logger uses tracing-subscriber compact formatting and parses the environment directives with a default INFO directive. Otherwise it filters to `rustup=INFO` and uses `EventFormatter` for concise CLI output. Optional telemetry installs a second tracing layer filtered at TRACE by default.

## Dependencies

The module depends on `tracing`, `tracing_subscriber`, `anstyle`, `Process`, and `NotificationLevel`. Optional telemetry uses `opentelemetry`, `opentelemetry_otlp`, and `opentelemetry_sdk`.

## Integration Points

`rustup-init.rs` installs the subscriber before dispatch. `common::update_console_filter()` later uses the reload handle to switch default console verbosity for `--quiet` and `--verbose` when `RUSTUP_LOG` is absent.

## Risks

Logging affects both human output and snapshot tests. The default formatter intentionally differs from standard tracing output, while `RUSTUP_LOG` opts into compact tracing format. ANSI handling relies on `Process` stderr translation. Telemetry setup can panic if called outside the expected runtime context and must flush spans on guard drop.

## Test and Build Signals

Signals include CLI UI output under normal, quiet, verbose, and `RUSTUP_LOG` modes; color/no-color terminal behavior; compilation with and without the `otel` feature; and telemetry smoke tests that ensure startup and shutdown do not block or panic.
