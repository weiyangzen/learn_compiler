# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lib.rs

## Purpose

`lib.rs` is the root of the rust-analyzer library crate. It declares crate-level features, module structure, public exports, shared JSON deserialization helpers, a default-return macro, and optional DHAT allocator/profiler globals.

## Important APIs and Data Structures

- `MINIMUM_SUPPORTED_TOOLCHAIN_VERSION` records the oldest Rust toolchain expected to work with this revision.
- Public modules and exports include `cli`, `config`, `lsp`, `tracing`, `server_capabilities`, `main_loop`, `ws_to_crate_graph`, and `version`.
- Private modules define the server implementation pieces: command, diagnostics, discover, flycheck, line indexing, main loop, memory documents, operation queues, reload, target spec, task pool, test runner, global state, and handlers.
- `from_json<T>` deserializes a `serde_json::Value` into a typed value with contextual error text.
- `try_default!` is a crate-local macro that returns `Ok(Default::default())` when an `Option` is `None`.
- With the `dhat` feature, `ALLOC` becomes the global allocator and `DHAT_PROFILER` stores an optional profiler.

## Control Flow

At compile time, the crate conditionally enables `rustc_private` and imports `rustc_driver` when built with `in-rust-tree`. It always imports `ra_ap_rustc_type_ir` as `rustc_type_ir`. Module declarations determine visibility boundaries: LSP conversion and config are public, while handler modules are crate-private under `handlers`.

Runtime flow exposed from this file is minimal. Callers use re-exported `main_loop` and `server_capabilities`; request/notification handlers and global state are reached through internal dispatch. `from_json` clones a JSON value and delegates to serde, attaching the logical object name and original JSON on error. `try_default!` is used throughout handlers to make missing/excluded-file cases return an empty successful response.

## Dependencies

The file depends on `semver`, `serde`, optional `dhat`, and the internal module tree. It also depends on feature flags `in-rust-tree`, `dhat`, and test-only `integrated_benchmarks`.

## Integration Points

`lib.rs` is the crate's external API surface for embedding the language server main loop and capability generation. It also anchors the internal handler layout used by LSP dispatch. The `lsp_ext` alias connects the root crate with custom LSP extension definitions, and the test-only integrated benchmarks are included from here.

## Risks

Changing module visibility or re-exports can break downstream crates or binaries that use rust-analyzer as a library. Bumping `MINIMUM_SUPPORTED_TOOLCHAIN_VERSION` requires checking matching compatibility cleanup comments. `try_default!` makes many handler failures intentionally silent for excluded files; changing it would affect LSP response behavior. Optional allocator globals affect process-wide allocation behavior when profiling is enabled.

## Test and Build Signals

Primary signals are successful crate compilation across default, `in-rust-tree`, `dhat`, and test configurations. Public API users should still resolve `server_capabilities`, `main_loop`, `ws_to_crate_graph`, and `version`. `from_json` failures should include the object name and offending JSON. With `dhat`, memory usage requests in `request.rs` rely on `DHAT_PROFILER` existing.
