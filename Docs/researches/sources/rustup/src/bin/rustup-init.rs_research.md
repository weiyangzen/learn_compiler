# Research: sources/rustup/src/bin/rustup-init.rs

## Purpose

`rustup-init.rs` is the executable entry point for the rustup binary. The binary is a "chimera": it selects rustup CLI mode, setup mode, proxy mode, or Windows uninstall cleanup based on its own executable name.

## Important APIs and Data Structures

- `main()` creates the `Process`, initializes Tokio, tracing, and telemetry when enabled, then exits with the selected rustup exit code.
- `run_rustup()` opens and closes trace files when `RUSTUP_TRACE_DIR` is set.
- `run_rustup_inner()` dispatches by `process.name()`.
- `do_recursion_guard()` rejects proxy recursion beyond `RUST_RECURSION_COUNT_MAX`.
- `pre_rustup_main_init()` applies Windows DLL search hardening before normal startup.

## Control Flow

Startup performs optional Windows pre-main initialization, creates a multithreaded Tokio runtime sized from process I/O thread count, installs tracing, and calls `run_rustup_inner()`. Dispatch sends `rustup` to normal CLI mode, `rustup-init` or `rustup-setup*` to setup mode, `rustup-gc-*` to Windows uninstall completion, and all other valid proxyable names to proxy mode. Unknown or missing executable names become CLI errors.

Errors are printed through `common::report_error()` and terminate the process with status `1`; successful `utils::ExitCode` values are passed directly to `std::process::exit`.

## Dependencies

This file depends on `anyhow`, `cfg_if`, Tokio, tracing subscriber reload handles, rs-tracing macros, `Process`, `utils`, and the CLI modules declared in `sources/rustup/src/cli.rs`. It also depends on tool proxy validation through `is_proxyable_tools`.

## Integration Points

It is the central integration point for `rustup_mode`, `setup_mode`, `proxy_mode`, and `self_update` cleanup. Proxy execution ultimately reaches `sources/rustup/src/cli/proxy_mode.rs`, while installer execution reaches setup mode and self-update logic.

## Risks

Executable-name dispatch is sensitive to file names and platform suffix behavior. A broken recursion guard would allow infinite proxy loops. Global tracing setup must happen before mode dispatch but only once. Windows DLL hardening must run early enough to protect downloaded installer executions.

## Test and Build Signals

Signals include successful invocation as `rustup`, `rustup-init`, renamed `rustup-setup(2)`, and proxy names like `rustc`; recursion-count failure tests; Windows builds covering `rustup-gc-*`; and CLI UI tests that verify help, version, error reporting, and exit codes.
