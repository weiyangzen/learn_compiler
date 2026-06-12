# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/flags.rs

## Purpose
This file defines the command-line grammar for the rust-analyzer binary using `xflags`, plus hand-written parsing helpers for verbosity, output format, and severity.

## Important APIs/Data Structures
The `xflags!` block declares top-level `rust-analyzer` flags and subcommands: `lsp-server`, `parse`, `symbols`, `highlight`, `analysis-stats`, `run-tests`, `rustc-tests`, `diagnostics`, `unresolved-references`, `prime-caches`, `ssr`, `search`, `lsif`, and `scip`. Generated structs include `RustAnalyzer`, `RustAnalyzerCmd`, and one struct per command. Manual enums include `OutputFormat::Csv` and `Severity::{Weak, Warning, Error}`.

## Control Flow
At runtime, `RustAnalyzer::from_env_or_exit` parses process arguments. `main.rs` uses the generated `RustAnalyzerCmd` enum to dispatch. `RustAnalyzer::verbosity` maps `--quiet` and repeated `--verbose` flags to `Verbosity`.

## Dependencies
It depends on `xflags`, `ide_ssr` pattern/rule parsing, `PathBuf`, `FromStr`, and the local `Verbosity` enum.

## Integration Points
This file is the contract between the executable CLI and all command modules. Generated code must be kept synchronized with the `xflags!` grammar by running the documented `UPDATE_XFLAGS=1 cargo build` workflow when grammar changes.

## Risks
The generated section is checked into source; editing the grammar without regenerating generated structs can break parsing or dispatch. Many subcommands are marked unstable in help text, so external scripts using them may be exposed to churn.

## Test/Build Signals
Compilation validates generated command structs used by `main.rs` and subcommand impls. Invalid `OutputFormat` or `Severity` strings produce parser errors through their `FromStr` implementations.
