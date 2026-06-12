# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/ratoml.rs

## Purpose
This file tests rust-analyzer TOML configuration discovery and live updates. It verifies precedence among client config, user config, workspace-root `rust-analyzer.toml`, child configs, and virtual workspaces.

## Important APIs and Data Structures
`RatomlTest` owns a `Server`, fixture file paths, and helper methods for querying config, creating, editing, and deleting files. It uses extension requests `InternalTestingFetchConfig` and responses such as `AssistEmitMustUse` and `CheckWorkspace`.

## Control Flow
Tests create fixture projects with selected roots and optional client config, query a config option for a target file index, mutate config files through LSP-like file operations, and query again. Scenarios cover user config detection, create/modify/delete user config, workspace root inheritance, child override, multiple roots, multiple config files in one source root, root config update/delete, and virtual workspace behavior.

## Dependencies
It depends on `support::{Project, Server}`, `TestDir`, LSP file operation types, rust-analyzer config and extension APIs, serde JSON, paths, and `skip_slow_tests`.

## Integration Points
The tests exercise config loading, watched-file updates, user config directory handling, workspace root mapping, and internal testing extension plumbing.

## Risks
Several cases are ignored or commented as flaky, invalid, or not yet implemented. The harness has limited ability to emulate client-driven config fetches. Tests that manipulate user config need process-wide locking to avoid env-var races.

## Test/Build Signals
Passing non-ignored ratoml tests signal that config files are discovered and reloaded correctly. Ignored tests document expected behavior that is currently flaky or missing.
