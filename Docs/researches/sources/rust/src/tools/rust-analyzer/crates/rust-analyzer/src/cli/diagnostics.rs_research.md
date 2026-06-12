# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/diagnostics.rs

## Purpose
This file implements the `diagnostics` CLI command, which loads a project and reports rust-analyzer diagnostics for non-library source files, failing the command if an error diagnostic is found.

## Important APIs/Data Structures
`flags::Diagnostics::run` spawns a larger-stack thread and calls `run_`. `all_modules` traverses all crate root modules and children. The command uses `DiagnosticsConfig::test_sample`, `AssistResolveStrategy::None`, and CLI `Severity` filtering.

## Control Flow
The command configures Cargo/sysroot/proc-macro loading, loads the workspace, wraps the database in `AnalysisHost`, collects non-library modules, and iterates each unique file. For every diagnostic above the requested severity, it prints crate, file, severity, code, range, and message through `ProgressReport`. It records whether any error severity was found and bails after the scan if so.

## Dependencies
It depends on `project_model`, `load_cargo`, `hir`, `ide`, `ide_db`, `rustc_hash`, and the local progress-report helper.

## Integration Points
This command bridges project loading and the IDE diagnostics engine for batch use. It is suitable for CI-like diagnostic scans where build scripts and proc macros can be configured from flags.

## Risks
Only non-library source roots are reported, so dependency diagnostics are ignored. `unwrap()` on diagnostics and line-index calls assumes IDE operations succeed. Error exit is based only on `Severity::Error`; warnings can be printed without failing.

## Test/Build Signals
The visible signal is the diagnostic list followed by `diagnostic scan complete`. A nonzero failure is produced by `anyhow::bail!("diagnostic error detected")` when errors are found.
