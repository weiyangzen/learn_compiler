# Research: sources/rust/src/tools/miri/src/bin/miri.rs

## Purpose

This is the main executable for Miri. It acts as a rustc driver wrapper, parses Miri-specific `-Zmiri-*` options, configures rustc callbacks, selects the interpreted entry point, and invokes Miri interpretation or dependency compilation.

## Important APIs/Data Structures

- `MiriCompilerCalls` implements `rustc_driver::Callbacks` for actual interpretation.
- `MiriDepCompilerCalls` implements callbacks for dependency compilation when Miri is acting as rustc.
- `ManySeedsConfig` configures parallel multi-seed execution.
- `entry_fn` chooses rustc's entry point or an exported `miri_start` with a checked signature.
- `make_miri_codegen_backend` uses `DummyCodegenBackend` while borrowing target feature config from the real backend.
- `parse_comma_list`, `parse_rate`, and `parse_range` support CLI parsing.
- `exit` deinitializes loggers and registers native-lib return codes before terminating.

## Control Flow

`main` snapshots the environment, obtains raw rustc args, handles `MIRI_BE_RUSTC=host` by becoming normal rustc, and handles `MIRI_BE_RUSTC=target` by compiling dependencies with Miri defaults. Otherwise it installs Miri ICE/logging hooks, parses args into rustc arguments, interpreted-program arguments, and `MiriConfig`. It validates incompatible settings, configures parallelism for many-seeds, optionally starts native-lib tracing, then runs rustc with `MiriCompilerCalls`.

In `after_analysis`, compilation diagnostics are flushed, late loggers are initialized, the executable entry is found, config is finalized, cwd may be adjusted, warnings are emitted for unsupported optimization choices, and Miri executes either GenMC mode, many-seeds mode, or a single evaluation.

## Dependencies

The file depends heavily on rustc-private crates (`rustc_driver`, `rustc_interface`, `rustc_middle`, `rustc_session`, `rustc_hir*`, `rustc_codegen_ssa`, etc.) and Miri library APIs such as `MiriConfig`, `eval_entry`, `run_genmc_mode`, `GenmcConfig`, borrow-tracker settings, provenance mode, and native-lib support.

## Integration Points

`cargo-miri` and rustc invocations call this binary. `log/setup.rs` handles logging. Dependency builds use `MIRI_BE_RUSTC`. GenMC flags are parsed through `GenmcConfig::parse_arg` and validated through `GenmcConfig::validate`. Miri default rustc arguments are inserted before user rustc args.

## Risks

Argument parsing is hand-written and order-sensitive for options such as Tree Borrows modifiers. Incorrect forwarding can send options to rustc instead of Miri or vice versa. `exit` must be used instead of direct process exit to flush tracing. Many-seeds runs executions in one process and warns about native library global state leakage. GenMC, strict provenance, weak-memory, and native-lib settings have explicit incompatibilities that must stay enforced.

## Test/Build Signals

Signals include `./miri run`, `cargo miri`, dependency builds with `MIRI_BE_RUSTC`, tests for each `-Zmiri-*` flag, many-seeds tests, GenMC-mode validation, native-lib tracing startup, and logger/tracing cleanup on failures.
