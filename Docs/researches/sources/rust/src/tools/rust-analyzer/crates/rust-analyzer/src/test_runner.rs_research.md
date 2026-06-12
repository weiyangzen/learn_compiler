# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/test_runner.rs

## Purpose
This file runs `cargo test` for a selected rust-analyzer test target and streams machine-readable test progress back to the server. It wraps cargo's JSON test output into `CargoTestMessage` values so higher layers can report per-test status.

## Important APIs and Data Structures
`TestState` models started, ok, ignored, and failed test events, including optional stdout. `CargoTestOutput` distinguishes individual tests, suites, EOF completion, and custom non-JSON lines. `CargoTestOutputParser` implements `JsonLinesParser<CargoTestMessage>`. `TestTarget` carries package, target name, and `TargetKind`. `CargoTestHandle` owns a spawned `CommandHandle`.

## Control Flow
`CargoTestHandle::new` builds a cargo command rooted at the workspace, applies package and target selectors, appends `--no-fail-fast`, manifest path, cargo options, optional test path, and JSON test output flags. Each stdout line is parsed as `CargoTestOutput`; malformed or non-JSON lines become `Custom`. EOF synthesizes `Finished`.

## Dependencies
It depends on `crossbeam_channel`, `serde_json`, `project_model::TargetKind`, `toolchain::Tool`, `paths`, `crate::command`, and `crate::flycheck::CargoOptions`.

## Integration Points
The module integrates cargo execution with rust-analyzer command handling. Consumers receive `CargoTestMessage` over a channel, preserving the `TestTarget` with every parsed event.

## Risks
JSON output requires `-Z unstable-options` and `RUSTC_BOOTSTRAP=1`, so behavior can shift with cargo nightly internals. Unknown target kinds only warn and may run a less precise command. Custom line fallback prevents hard failure but may hide schema drift.

## Test/Build Signals
Build signal is compilation of the parser and command construction against cargo/rust-analyzer APIs. Runtime coverage should come from LSP or CLI tests that run test commands and observe started, failed, ignored, and EOF events.
