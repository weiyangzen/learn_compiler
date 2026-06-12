# Research: sources/rust/src/tools/miri/src/bin/log/setup.rs

## Purpose

This module initializes and tears down Miri's logging and optional tracing. It coordinates Rust compiler logging, Miri-specific `MIRI_LOG` behavior, Chrome trace generation, and Miri backtrace configuration.

## Important APIs/Data Structures

- `TracingGuard` owns the optional Chrome tracing flush guard and ensures the type always has `Drop`.
- `rustc_logger_config()` merges `RUSTC_LOG` and `MIRI_LOG`.
- `LOGGER_INITED: OnceLock<Mutex<Option<TracingGuard>>>` ensures process-global logger setup runs only once and keeps a guard for later teardown.
- `init_early_loggers`, `init_late_loggers`, and `deinit_loggers` are the public API.

## Control Flow

Early initialization only starts rustc logging if `RUSTC_LOG` is set. Late initialization always initializes if not already done, optionally adding the Chrome tracing layer when `MIRI_TRACING` is set. `MIRI_LOG` acts as a default for `RUSTC_LOG`; a plain level is expanded to CTFE and Miri targets. Late setup also maps `MIRI_BACKTRACE` to `CtfeBacktrace`. `deinit_loggers` drops the saved guard so trace files are flushed before process exit.

## Dependencies

The module depends on `rustc_driver`, `rustc_log`, `rustc_middle::TyCtxt`, `rustc_session::{CtfeBacktrace, EarlyDiagCtxt}`, environment variables, and optionally `tracing_chrome`.

## Integration Points

`src/bin/miri.rs` initializes early loggers before parsing Miri execution, late loggers when interpretation begins, and deinitializes through its custom `exit` helper. `MIRI_TRACING` requires the `tracing` feature.

## Risks

Global logger initialization can only happen once, so early initialization changes later logging behavior. If `deinit_loggers` is skipped because the process exits directly, Chrome trace JSON may be incomplete. `MIRI_TRACING` without the feature is a fatal error.

## Test/Build Signals

Signals include running Miri with `MIRI_LOG=trace`, `RUSTC_LOG=...`, `MIRI_BACKTRACE=full`, and `MIRI_TRACING=1` in tracing-enabled builds. Trace files should be valid JSON after normal Miri exit.
