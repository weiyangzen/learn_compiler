# Research: sources/rust/compiler/rustc_log/src/lib.rs

## Purpose

`rustc_log` provides a lightweight logging initialization API for rustc crates and debugging tools. It bridges rustc's `tracing` setup without requiring users to depend on `rustc_driver`.

## Important APIs and Data Structures

- `LoggerConfig` stores raw environment-variable results for filter, color, entry/exit verbosity, thread IDs, backtraces, JSON mode, output target, wrap width, and line drawing.
- `LoggerConfig::from_env` derives related variables from a chosen base name such as `LOG`.
- `init_logger` installs the default subscriber stack.
- `init_logger_with_additional_layer` lets callers provide a registry with custom layers.
- `BuildSubscriberRet` is a trait alias-like bound for compatible subscriber registries.
- `BacktraceFormatter` emits forced backtraces for matching tracing targets.
- `stdout_isatty`, `stderr_isatty`, and `Error` support configuration and diagnostics.

## Control Flow

Initialization first builds an `EnvFilter`, defaulting to `WARN` when no filter is present. It then parses color, entry/exit, thread-ID, line, JSON, output-file, wraptree, and backtrace options. Output goes to a configured file when possible or stderr otherwise.

When JSON mode is enabled, it constructs a `tracing_subscriber::fmt` JSON layer with source locations and span lists. Otherwise it builds a `tracing_tree::HierarchicalLayer` with optional color, indentation, wraparound, line drawing, and thread names/IDs. The caller-provided subscriber registry receives this layer and the filter. If a backtrace target is configured, a second formatting layer writes forced backtraces for events whose target contains the configured string.

## Dependencies

The module depends on `std` environment, filesystem, terminal detection, formatting, I/O, and `Mutex`, plus `tracing`, `tracing_core`, `tracing_subscriber`, and `tracing_tree`. It re-exports the tracing crates so consumers can share rustc's versions.

## Integration Points

Rustc tools call `rustc_log::init_logger(LoggerConfig::from_env("LOG"))`. `rustc_driver_impl` can use `init_logger_with_additional_layer` to add custom tracing collection without depending directly on every subscriber type. Environment variable naming must stay synchronized with rustc developer-guide documentation.

## Risks

Global tracing subscriber installation can only happen once, so repeated initialization returns `AlreadyInit`. Invalid color or wraptree values are explicit errors, while output-file creation falls back to stderr after printing an error. Backtrace capture is forced and can be expensive. JSON and tree modes have different span-event behavior, so changes may affect log consumers.

## Test and Build Signals

Signals include successful initialization with absent config, invalid color/wraptree errors, file-output fallback behavior, JSON output shape, tree output with and without TTY color, thread-ID toggles, backtrace-target matching, and correct `AlreadyInit` errors on repeated setup.
