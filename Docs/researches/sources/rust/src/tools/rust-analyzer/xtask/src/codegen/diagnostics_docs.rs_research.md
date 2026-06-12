# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/diagnostics_docs.rs

## Purpose
This generator builds diagnostic documentation from tagged comments in diagnostic handlers.

## Important APIs/Data Structures
`Diagnostic` stores id, source `Location`, and documentation text. `is_valid_diagnostic_name` enforces lowercase ASCII names without whitespace.

## Control Flow
`generate` collects diagnostics and returns immediately in check mode. Outside check mode it renders markdown sections and writes `docs/book/src/diagnostics_generated.md`. Collection scans Rust files under `crates/ide-diagnostics/src/handlers` and extracts `Diagnostic:` comment blocks.

## Dependencies
It depends on shared codegen helpers, `project_root`, `util::list_rust_files`, and standard filesystem/I/O APIs.

## Integration Points
Diagnostic handler comments are the source of truth for generated user-facing documentation.

## Risks
Check mode does not verify output freshness because docs are intentionally not generated in that mode. Invalid diagnostic names panic during generation.

## Test/Build Signals
There is no inline test. Practical validation is `cargo xtask codegen diagnostics-docs` and inspecting/generated docs in release workflows.
