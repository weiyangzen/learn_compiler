# Research: sources/rust/compiler/rustc_driver_impl/src/lib.rs

## Purpose

`lib.rs` is the main implementation of the rustc driver: it initializes logging and handlers, parses command-line options, creates compiler sessions, runs parsing/expansion/analysis/codegen/linking, handles informational output, and reports ICEs.

## Important APIs/Data Structures

Public APIs include `Callbacks`, `TimePassesCallbacks`, `run_compiler`, `Compilation`, `describe_lints`, `describe_flag_categories`, `HandledOptions`, `handle_options`, `handle_help`, `catch_with_exit_code`, `install_ice_hook`, logger initialization functions, `install_ctrlc_handler`, and `main`. Constants include `EXIT_SUCCESS`, `EXIT_FAILURE`, and `DEFAULT_BUG_REPORT_URL`. It also declares modules `args`, `pretty`, `highlighter`, `print`, `session_diagnostics`, and platform `signal_handler`.

## Control Flow

`main` initializes logging, signal handling, ICE handling, Ctrl-C handling, and then calls `run_compiler` under `catch_with_exit_code`. `run_compiler` drops argv[0], expands argfiles, handles early options and `--explain`, builds session config, lets callbacks mutate config, and invokes `interface::run_compiler`. Inside the compiler callback it handles lint/help/print/link-only paths, parses the crate, optionally pretty-prints, runs callback hooks, enters the global context for expansion, dep-info, interface writing, analysis, MIR emission, codegen, and linking.

## Dependencies

This file depends on most compiler subsystems: AST, parser, session/config, interface, codegen traits, metadata, linting, target specs, diagnostics, markdown rendering, profiling, logging, and standard process/filesystem/panic APIs. Platform handling depends on `signal_handler`, `ctrlc`, and Windows debugger bindings behind `cfg`.

## Integration Points

This is the orchestration layer used by the `rustc` binary and custom rustc drivers. `Callbacks` are the extension points for tools. It integrates with `rustc_interface`, codegen backends, lint stores, error-code explanations, rlink processing, crate-info printing, and ICE report generation.

## Risks

Startup ordering is delicate: arg expansion, unstable option checks, ICE path initialization, and session creation all happen before normal diagnostics are available. Help and print modes must avoid contaminating machine-readable output. ICE hooks run while panicking, so extra callbacks must not panic. Platform-specific signal and Ctrl-C behavior must match dependency `cfg`s.

## Test/Build Signals

Signals include rustc bootstrap success, command-line UI tests for help/version/print/explain options, rlink tests, pretty-print tests, lint listing tests, ICE reporting tests, Ctrl-C behavior, logging initialization, and codegen/linking integration tests.
