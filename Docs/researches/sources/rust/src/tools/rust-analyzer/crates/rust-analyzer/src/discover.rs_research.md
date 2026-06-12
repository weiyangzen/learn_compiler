# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/discover.rs

## Purpose
This file implements lazy project discovery for non-Cargo or custom build systems, currently centered on commands that output `rust-project.json`-compatible data. It wraps an external discovery command and parses JSON-line progress, error, and finished messages.

## Important APIs/data structures
`ARG_PLACEHOLDER` is the `{arg}` token replaced by a serialized `DiscoverArgument`. `DiscoverCommand` owns the command vector and message sender. `DiscoverArgument` serializes either a path or buildfile absolute path. `DiscoverHandle` owns the spawned `CommandHandle`. `DiscoverProjectData` is the wire JSON enum, while public `DiscoverProjectMessage` is the internal message enum carrying `ProjectJsonData`, errors, or progress strings. `DiscoverProjectParser` implements `JsonLinesParser`.

## Control flow
`DiscoverCommand::spawn` splits the configured command into executable and args, substitutes `{arg}` with JSON for the selected discovery argument, creates a toolchain-aware command in the requested current directory, and spawns it with `CommandHandle`. Each output line is parsed as `DiscoverProjectData`; valid data is converted into `DiscoverProjectMessage`, and invalid JSON is converted into an error message that includes the offending line. EOF emits no synthetic message.

## Dependencies
The file depends on `crossbeam_channel::Sender`, `paths` absolute and UTF-8 path types, `project_model::ProjectJsonData`, `serde`, `tracing`, `toolchain::command`, and `crate::command::{CommandHandle, JsonLinesParser}`.

## Integration points
`GlobalState` stores discovery handles and channels and receives `DiscoverProjectMessage` values during project loading. The finished message provides `ProjectJsonData` used to build rust-analyzer workspaces for external build systems.

## Risks
The command vector must be non-empty; `spawn` indexes `self.command[0]`. Buildfile conversion expects absolute UTF-8 paths. Invalid output is reported as a discovery error, so mixed stdout logging from a discovery tool can break project loading. Environment handling currently passes an empty extra-env map.

## Test/build signals
The `test_deserialization` test verifies progress, error, and finished JSON payloads deserialize as `DiscoverProjectData`. Build confidence also comes from any global-state project loading tests that exercise discovery channels.
