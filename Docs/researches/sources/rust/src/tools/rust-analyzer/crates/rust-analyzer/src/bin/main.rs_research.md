# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/bin/main.rs

## Purpose
This file is the rust-analyzer executable driver. It selects rustc-wrapper mode or normal mode, parses command-line flags, configures logging and allocators, dispatches batch subcommands, and runs the LSP server over stdio.

## Important APIs/Data Structures
`main` checks `RA_RUSTC_WRAPPER` and delegates to `rustc_wrapper::main` when set. `actual_main` parses `flags::RustAnalyzer`, sets up logging, computes verbosity, and dispatches `RustAnalyzerCmd`. `setup_logging` initializes tracing with `RA_LOG`, `RA_LOG_FILE`, `RA_PROFILE`, and related environment variables. `with_extra_thread` starts latency-sensitive work with an 8 MiB stack. `run_server` handles LSP initialization, configuration, capabilities, workspace roots, Rayon pool setup, and main-loop shutdown.

## Control Flow
Normal execution parses flags first, then runs either `lsp-server` or a batch CLI command. LSP mode can print schema/version and exit, or start a larger-stack thread that accepts stdio connections, parses `InitializeParams`, patches a known `lsp-types` diagnostics field mismatch, derives root/workspace paths, applies initialization options, sends capabilities, discovers workspaces if needed, initializes Rayon, and runs `rust_analyzer::main_loop`.

## Dependencies
This file depends on `lsp-server`, `lsp-types`, `serde_json`, `tracing`, `tracing-subscriber`, `paths`, `vfs`, `stdx`, and the rust-analyzer library APIs for config, version, capabilities, and main loop. Optional allocator dependencies are wired through compile-time features.

## Integration Points
It is the executable integration point for editors, CLI users, and Cargo rustc-wrapper invocations. It bridges CLI flag parsing, LSP protocol initialization, workspace configuration, tracing, thread sizing, and the library server loop.

## Risks
LSP startup has many fallible protocol and filesystem conversions; incorrect root URI handling can fall back to current directory. Logging setup failures are printed but do not stop startup. Global Rayon pool initialization can only happen once per process. Windows path-prefix normalization is platform-specific and can affect cache behavior.

## Test/Build Signals
There is a Windows-only unit test for drive-prefix patching. The rest is validated by binary smoke tests, LSP integration tests elsewhere, and operational signals such as version/schema output and successful LSP initialize/finish.
