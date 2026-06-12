# Research: sources/rustup/src/process.rs

## Purpose

This module abstracts process environment, arguments, terminal streams, current directory, progress rendering, and test process behavior. It lets rustup code run against real OS state or deterministic test state through one API.

## Important APIs and Data Structures

`Process` has `OsProcess` and feature-gated `TestProcess(TestContext)` variants. Main methods include `name`, `home_dir`, `cargo_home`, `rustup_home`, `io_thread_count`, `unpack_ram`, `var`, `var_opt`, `var_os`, `args`, `stdin/stdout/stderr`, `current_dir`, `progress_draw_target`, `color_choice`, and `concurrent_downloads`. `IoThreadCount` distinguishes default from user-specified thread counts. `OsProcess` caches tty state. Feature-gated `TestProcess` captures stdout/stderr and tracing guard state.

## Control Flow

Environment access routes to `std::env` for OS processes and to `TestContext.vars` for tests; empty values are treated as absent. IO thread count honors `RUSTUP_IO_THREADS`, rejecting zero, otherwise caps available parallelism at eight. Progress drawing is hidden in tests, otherwise enabled based on `RUSTUP_TERM_PROGRESS_WHEN` or tty detection. Color choice follows `RUSTUP_TERM_COLOR` with tty-aware auto fallback.

## Dependencies

It depends on `home::env`, `anstream`, `indicatif`, tracing subscriber types in tests, `file_source`, `terminal_source`, and standard env/io/thread APIs.

## Integration Points

Nearly every subsystem receives a `Process` to avoid direct global state: config, downloads, env var manipulation, CLI output, tests, and Windows registry/path helpers.

## Risks

Environment and args behavior differs intentionally between OS and tests, so missing test vars can change code paths. `RUSTUP_UNPACK_RAM` parsing silently returns `None` on parse failure. Progress/color behavior is environment-sensitive and tty-sensitive.

## Test/Build Signals

The local `term_color_choice` test verifies always/never/auto color behavior. Other modules use `TestProcess::with_vars`, stdout/stderr capture, and hidden progress targets extensively.
