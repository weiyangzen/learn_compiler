# Research: sources/rust/src/tools/rust-analyzer/lib/lsp-server/Cargo.toml

## Purpose
This manifest defines the `lsp-server` crate, a generic synchronous Language Server Protocol scaffold used for message transport, initialization handshakes, request/response types, and examples.

## Important APIs/Data Structures
- Package metadata sets `name = "lsp-server"`, version `0.7.9`, description, dual license, repository, and edition `2024`.
- Runtime dependencies include `log`, `serde`, `serde_derive`, `serde_json`, and workspace `crossbeam-channel`.
- Dev dependencies include `lsp-types`, `ctrlc`, workspace `anyhow`, `rustc-hash`, and `toolchain`.
- `[lints] workspace = true` opts into workspace lint configuration.

## Control Flow
Cargo uses this manifest to compile the public library in `src/lib.rs`, its internal transport/message modules, and examples such as `examples/minimal_lsp.rs`. Runtime dependencies support JSON-RPC/LSP serialization, logging, and channel-based message passing.

## Dependencies
The crate depends on crossbeam channels for its public `Connection` API, serde/serde_json for protocol values, and log for tracing. The examples depend on `lsp-types` request/notification constants and types, `anyhow` for error handling, `rustc-hash` for document storage, `toolchain` for command spawning, and `ctrlc` for documented cancellation examples.

## Integration Points
Language servers can depend on this crate to get stdio/TCP transports, LSP message types, request queues, initialization helpers, and shutdown handling while writing their own dispatch loop. rust-analyzer itself and examples use it as the protocol scaffold below higher-level server logic.

## Risks
- Dependency versions must remain compatible with the LSP type versions used by examples and downstream code.
- Public API changes affect any language server built on this scaffold.
- Dev dependencies are needed for examples and doctests; removing them can break documentation or sample builds.

## Test/Build Signals
Useful signals are `cargo check -p lsp-server`, `cargo test -p lsp-server`, and `cargo run -p lsp-server --example minimal_lsp` or equivalent example builds. Doctests in `src/lib.rs` also exercise initialization snippets.
