# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/flycheck.rs

## Purpose
This file runs `cargo check`, `cargo clippy`, rustc-compatible custom commands, or project-json flycheck runnables and turns their JSON-line output into internal flycheck messages. It provides asynchronous diagnostics production for rust-analyzer.

## Important APIs/data structures
Public configuration types include `InvocationStrategy`, `CargoOptions`, `Target`, `FlycheckConfigJson`, and `FlycheckConfig`. `FlycheckHandle` is the external control handle with `restart_workspace`, `restart_for_package`, `cancel`, `id`, and `generation`. `FlycheckMessage` reports diagnostics, diagnostic clearing, and progress. `ClearDiagnosticsKind`, `ClearScope`, `Progress`, and `PackageSpecifier` describe downstream state updates. Internally, `FlycheckActor`, `StateChange`, `FlycheckScope`, `DiagnosticsReceived`, `CheckMessage`, `CheckParser`, and `Substitutions` implement the worker event loop.

## Control flow
`FlycheckHandle::spawn` creates a `FlycheckActor` on a worker thread. Restart requests increment the shared diagnostics generation and send `StateChange::Restart`. The actor cancels any running command, debounces restarts for 50 ms, builds the correct command from cargo options, custom command args, or project-json runnables, then spawns it through `CommandHandle`. Output JSON lines are parsed by `CheckParser` into compiler artifacts or diagnostics. Artifacts clear package diagnostics and report crate progress; diagnostics clear stale diagnostics as needed and send `FlycheckMessage::AddDiagnostic`. On EOF, the actor joins the command, clears old diagnostics if the run was clean or successful, resets per-run state, and reports finish.

## Dependencies
The module depends on `cargo_metadata` diagnostic and message types, `crossbeam_channel`, `project_model` cargo and project-json types, `paths`, `toolchain`, `CommandHandle`, `JsonLinesParser`, `rustc_hash::FxHashMap`, `triomphe::Arc`, and `DiagnosticsGeneration`.

## Integration points
`GlobalState` owns flycheck handles and channels and consumes `FlycheckMessage` values to update diagnostics, status, and check fixes. `diagnostics/flycheck_to_proto.rs` consumes the re-exported rustc diagnostic types to produce LSP diagnostics. Target specs and workspace metadata determine package-scoped restarts.

## Risks
Cancellation, restart debouncing, and diagnostic clearing must remain coordinated to avoid stale diagnostics or dropped fresh diagnostics. Custom command substitution returns `None` when required placeholders lack values, which silently prevents a run after logging. Cargo target directory handling must avoid collisions and wrong working directories. The parser appends unrecognized lines to an error buffer, so tools that emit non-JSON can degrade diagnostics.

## Test/build signals
Unit tests cover placeholder substitution and `FlycheckConfig` display redaction for saved-file arguments. Broader validation comes from diagnostics mapper tests and integration tests that run flycheck through cargo or custom commands.
